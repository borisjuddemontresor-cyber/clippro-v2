import os
import re
import uuid
import shutil
import subprocess
from pathlib import Path
from typing import Optional

from fastapi import FastAPI, UploadFile, File, Form, BackgroundTasks, HTTPException
from fastapi.responses import HTMLResponse, FileResponse
from fastapi.middleware.cors import CORSMiddleware
import yt_dlp

app = FastAPI(title="ClipPro")

app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],
    allow_methods=["*"],
    allow_headers=["*"],
)

BASE_DIR = Path(__file__).resolve().parent
WORK_DIR = BASE_DIR / "workspace"
WORK_DIR.mkdir(exist_ok=True)

JOBS = {}


def check_ffmpeg():
    if not shutil.which("ffmpeg") or not shutil.which("ffprobe"):
        raise RuntimeError("ffmpeg ou ffprobe introuvable. Installe-le avec : sudo apt update && sudo apt install -y ffmpeg")


def get_video_duration(video_path: Path) -> float:
    cmd = [
        "ffprobe", "-v", "error",
        "-show_entries", "format=duration",
        "-of", "default=noprint_wrappers=1:nokey=1",
        str(video_path),
    ]
    result = subprocess.run(cmd, capture_output=True, text=True, check=True)
    return float(result.stdout.strip())


def download_youtube_video(url: str, output_dir: Path) -> Path:
    output_template = str(output_dir / "source.%(ext)s")
    cookies_file = BASE_DIR / "cookies.txt"

    ydl_opts = {
        "format": "bestvideo[height<=720][ext=mp4]+bestaudio[ext=m4a]/best[height<=720][ext=mp4]/best",
        "outtmpl": output_template,
        "merge_output_format": "mp4",
        "noplaylist": True,
        "quiet": True,
        "no_warnings": True,
        "extractor_args": {
            "youtube": {
                "player_client": ["ios", "mweb", "android"],
                "player_skip": ["webpage", "configs"],
            }
        },
        "http_headers": {
            "User-Agent": (
                "Mozilla/5.0 (iPhone; CPU iPhone OS 17_5 like Mac OS X) "
                "AppleWebKit/605.1.15 (KHTML, like Gecko) Version/17.5 Mobile/15E148 Safari/604.1"
            )
        },
    }

    if cookies_file.exists() and cookies_file.stat().st_size > 0:
        ydl_opts["cookiefile"] = str(cookies_file)

    try:
        with yt_dlp.YoutubeDL(ydl_opts) as ydl:
            ydl.download([url])
    except Exception as e:
        err_msg = str(e)
        if "Sign in to confirm you're not a bot" in err_msg or "bot" in err_msg.lower():
            raise RuntimeError(
                "YouTube bloque l'IP de ce serveur cloud. "
                "Solution : dépose un fichier 'cookies.txt' à la racine du dépôt GitHub/Codespace "
                "(exporté depuis une session YouTube connectée) OU importe directement ta vidéo locale."
            )
        raise RuntimeError(f"Échec du téléchargement YouTube : {err_msg}")

    files = list(output_dir.glob("source.*"))
    if not files:
        raise RuntimeError("La vidéo n'a pas pu être enregistrée après téléchargement.")
    return files[0]


def generate_clips_ffmpeg(
    job_id: str,
    source_path: Path,
    num_clips: int,
    clip_duration: int,
    hook_text: str,
):
    job_dir = WORK_DIR / job_id
    try:
        check_ffmpeg()
        JOBS[job_id]["status"] = "Analyse de la vidéo..."

        total_duration = get_video_duration(source_path)
        if total_duration <= 2:
            raise RuntimeError("La vidéo est trop courte pour être découpée.")

        actual_clip_len = min(float(clip_duration), total_duration)
        usable_span = max(0.0, total_duration - actual_clip_len)

        start_margin = min(usable_span * 0.08, 10.0)
        end_margin = max(0.0, usable_span - start_margin)

        if num_clips == 1 or end_margin <= start_margin:
            timestamps = [round(start_margin, 2)]
        else:
            step = (end_margin - start_margin) / (num_clips - 1)
            timestamps = [round(start_margin + i * step, 2) for i in range(num_clips)]

        safe_hook = re.sub(r"[^a-zA-Z0-9À-ÿ \-\!\?\'\.]", "", hook_text or "").strip()

        generated_files = []
        for idx, start_sec in enumerate(timestamps, start=1):
            JOBS[job_id]["status"] = f"Génération du clip {idx}/{len(timestamps)}..."
            out_name = f"clip_{idx}.mp4"
            out_path = job_dir / out_name

            vf_filters = [
                "scale=720:1280:force_original_aspect_ratio=increase",
                "crop=720:1280",
            ]

            if safe_hook:
                escaped_hook = safe_hook.replace(":", "\\:").replace("'", "")
                vf_filters.append(
                    f"drawtext=text='{escaped_hook}':fontcolor=white:fontsize=34:"
                    "box=1:boxcolor=black@0.65:boxborderw=14:x=(w-text_w)/2:y=110"
                )

            cmd = [
                "ffmpeg", "-y",
                "-ss", str(start_sec),
                "-t", str(actual_clip_len),
                "-i", str(source_path),
                "-vf", ",".join(vf_filters),
                "-c:v", "libx264",
                "-preset", "ultrafast",
                "-crf", "26",
                "-threads", "2",
                "-c:a", "aac",
                "-b:a", "128k",
                "-movflags", "+faststart",
                str(out_path),
            ]

            proc = subprocess.run(cmd, capture_output=True, text=True)
            if proc.returncode != 0:
                raise RuntimeError(f"Erreur FFmpeg sur le clip {idx} : {proc.stderr[-300:]}")

            generated_files.append({
                "index": idx,
                "start": start_sec,
                "duration": round(actual_clip_len, 1),
                "url": f"/api/download/{job_id}/{out_name}",
                "filename": out_name,
            })

        if source_path.exists():
            source_path.unlink(missing_ok=True)

        JOBS[job_id]["status"] = "Terminé"
        JOBS[job_id]["done"] = True
        JOBS[job_id]["clips"] = generated_files

    except Exception as e:
        JOBS[job_id]["status"] = "Échec"
        JOBS[job_id]["error"] = str(e)
        JOBS[job_id]["done"] = True


def process_youtube_job(job_id: str, url: str, num_clips: int, clip_duration: int, hook_text: str):
    job_dir = WORK_DIR / job_id
    try:
        JOBS[job_id]["status"] = "Téléchargement depuis YouTube..."
        source_path = download_youtube_video(url, job_dir)
        generate_clips_ffmpeg(job_id, source_path, num_clips, clip_duration, hook_text)
    except Exception as e:
        JOBS[job_id]["status"] = "Échec"
        JOBS[job_id]["error"] = str(e)
        JOBS[job_id]["done"] = True


@app.get("/", response_class=HTMLResponse)
async def serve_ui():
    html_file = BASE_DIR / "index.html"
    return html_file.read_text(encoding="utf-8")


@app.post("/api/generate")
async def start_generation(
    background_tasks: BackgroundTasks,
    youtube_url: Optional[str] = Form(None),
    video_file: Optional[UploadFile] = File(None),
    num_clips: int = Form(3),
    clip_duration: int = Form(30),
    hook_text: Optional[str] = Form(""),
):
    num_clips = max(1, min(10, num_clips))
    clip_duration = max(5, min(90, clip_duration))

    has_file = video_file is not None and bool(video_file.filename)
    has_url = youtube_url is not None and bool(youtube_url.strip())

    if not has_file and not has_url:
        raise HTTPException(status_code=400, detail="Fournis un lien YouTube ou sélectionne un fichier vidéo.")

    job_id = uuid.uuid4().hex[:10]
    job_dir = WORK_DIR / job_id
    job_dir.mkdir(parents=True, exist_ok=True)

    JOBS[job_id] = {
        "id": job_id,
        "source": video_file.filename if has_file else youtube_url.strip(),
        "status": "En file d'attente...",
        "done": False,
        "error": None,
        "clips": [],
    }

    if has_file:
        ext = Path(video_file.filename).suffix or ".mp4"
        dest_path = job_dir / f"upload{ext}"
        try:
            with open(dest_path, "wb") as buffer:
                shutil.copyfileobj(video_file.file, buffer, length=1024 * 1024)
        finally:
            await video_file.close()

        background_tasks.add_task(
            generate_clips_ffmpeg,
            job_id,
            dest_path,
            num_clips,
            clip_duration,
            hook_text or "",
        )
    else:
        background_tasks.add_task(
            process_youtube_job,
            job_id,
            youtube_url.strip(),
            num_clips,
            clip_duration,
            hook_text or "",
        )

    return {"job_id": job_id}


@app.get("/api/status/{job_id}")
async def get_status(job_id: str):
    if job_id not in JOBS:
        raise HTTPException(status_code=404, detail="Tâche introuvable.")
    return JOBS[job_id]


@app.get("/api/download/{job_id}/{filename}")
async def download_clip(job_id: str, filename: str):
    safe_name = Path(filename).name
    file_path = WORK_DIR / job_id / safe_name
    if not file_path.exists():
        raise HTTPException(status_code=404, detail="Fichier introuvable.")
    return FileResponse(path=file_path, media_type="video/mp4", filename=safe_name)