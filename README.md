# orizon-cftv

Continuous cloud recording for CCTV cameras, as a backup for the local DVR/NVR.

- Local agent that records RTSP cameras with FFmpeg in segments and uploads them to Cloudflare R2.
- Search and playback of recordings by camera, date and time.
- Multiple customers, with isolation and access roles.
- Automatic retention and daily report.

Architecture diagrams: [`architecture/`](architecture).

Status: planning.
