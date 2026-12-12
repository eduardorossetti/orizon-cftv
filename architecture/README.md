# Architecture

Overview of how Orizon CFTV records CCTV cameras on the client network and keeps the recordings in the cloud. The product scope is in the [`README.md`](../README.md). The project is in the planning phase: anything not yet decided is marked as "to be defined".

## Application

![Application architecture](application.svg)

A local agent (Node.js and FFmpeg) runs on a mini PC inside the client network and reads the IP cameras or the DVR over RTSP. It records 5-minute MP4 segments with FFmpeg, without re-encoding, and keeps them in a local queue on disk. For each segment, the agent asks the API (Fastify) for a signed upload URL, uploads the file straight to a private Cloudflare R2 bucket and only deletes the local copy after the upload is confirmed; it also sends a heartbeat to the API every 60 seconds. The API records each segment in PostgreSQL (client, site, camera, start, end and size). Technicians and clients search recordings in the web panel (Next.js), and the API always answers from PostgreSQL, never by listing the bucket. The player plays each segment straight from R2 through a short-lived signed URL.

## Infrastructure and deploy

![Infrastructure and deploy](infrastructure.svg)

The agent reads the cameras inside the client network, so no port is opened to the internet, and talks to the server only over outbound HTTPS: signed URL, upload confirmation and heartbeat. Segments stay on the mini PC disk until the upload is confirmed, which covers internet outages. Video goes straight from the agent to R2 and never passes through the server. On the server, the API and the panel run next to PostgreSQL; an API routine deletes expired segments from R2 and PostgreSQL, and the API sends the daily report over SMTP. The server hosting (VPS or cloud), the HTTPS proxy, CI and deploy are to be defined.

## Technologies

![Technologies by layer](stack.svg)

The stack recorded in the brief is a pnpm and Turborepo monorepo with `apps/api` (Fastify, Drizzle, PostgreSQL, R2), `apps/web` (Next.js, Tailwind CSS), `apps/agent` (Node.js and FFmpeg) and `packages/shared` (Zod). Still open: Redis and BullMQ in the pilot, retention (3 to 7, 15 or 30 days), recording through the DVR/NVR or straight from each camera's RTSP, and re-encoding to cut storage cost, which needs an H.264/H.265 encoder and a review of the FFmpeg license.
