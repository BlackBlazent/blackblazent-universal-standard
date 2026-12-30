# Video Engineering Skills & Feature Catalog

This directory covers the technical systems that ingest, inspect, process, edit, render, encode, validate and deliver video.

The slash commands are proposed generic skill labels, not built-in commands.

## 1. Media processing and management

`/media-ingest`, `/media-probe`, `/media-inspect`, `/media-index`, `/media-catalog`, `/media-transcode`, `/media-convert`, `/media-relocate`, `/media-relink`, `/media-proxy`, `/media-optimized`, `/media-cache`, `/media-thumbnail`, `/media-waveform`, `/media-preview`, `/media-metadata`, `/media-validation`, `/media-batch`, `/media-watch-folder`, `/media-deduplication`.

Functions: import/init media; inspect streams and metadata; index and catalog assets; convert formats; relink missing media; generate proxies, optimized media, thumbnails, waveforms and previews; validate, batch-process and deduplicate assets.

## 2. Video decoding and encoding

`/video-decode`, `/video-encode`, `/video-transcode`, `/video-compress`, `/video-decompress`, `/codec-detection`, `/codec-configuration`, `/codec-optimization`, `/bitrate-control`, `/constant-bitrate`, `/variable-bitrate`, `/crf-encoding`, `/hardware-encoding`, `/software-encoding`, `/hardware-decoding`, `/pixel-format`, `/chroma-subsampling`, `/profile-level`, `/gop-configuration`, `/keyframe-interval`, `/two-pass-encoding`, `/lossless-encoding`, `/high-quality-encoding`, `/batch-encoding`, `/adaptive-encoding`.

Functions: decode and encode streams; configure codec, bitrate, CRF, profiles, pixel formats, chroma sampling, GOP/keyframes; choose hardware/software paths; generate adaptive renditions and batch outputs.

## 3. Video formats and containers

`/mp4`, `/mov`, `/mkv`, `/webm`, `/avi`, `/mxf`, `/mpeg-ts`, `/prores`, `/dnxhr`, `/h264`, `/h265`, `/av1`, `/vp9`, `/image-sequence`, `/exr-sequence`, `/png-sequence`, `/jpeg-sequence`, `/alpha-video`, `/format-validation`.

Understand the distinction between a container and a codec. Validate codec/container compatibility, audio streams, metadata, alpha support, frame rate, dimensions and delivery requirements.

## 4. Timeline engineering

`/timeline-engine`, `/timeline-parser`, `/timeline-serialization`, `/timeline-sync`, `/timeline-timebase`, `/timeline-precision`, `/timeline-snapping`, `/timeline-ripple`, `/timeline-roll`, `/timeline-slip`, `/timeline-slide`, `/timeline-trim`, `/timeline-split`, `/timeline-merge`, `/timeline-multitrack`, `/timeline-overlap`, `/timeline-transition`, `/timeline-nesting`, `/timeline-playback`, `/timeline-frame-accurate`, `/timeline-audio-sync`, `/timeline-ruler`, `/timeline-undo-redo`, `/timeline-conflict-detection`.

Functions: represent edits precisely; calculate clip source ranges and timeline ranges; manage tracks, overlaps, transitions, nesting, snapping, history, playback and synchronization. Prefer integer frame/timebase arithmetic or rational timestamps over imprecise floating-point accumulation.

## 5. Rendering engine

`/render-engine`, `/render-pipeline`, `/render-queue`, `/render-worker`, `/render-scheduler`, `/render-dispatcher`, `/render-composition`, `/render-frame`, `/render-sequence`, `/render-preview`, `/render-final`, `/render-background`, `/render-parallel`, `/render-multithread`, `/render-cache`, `/render-incremental`, `/render-priority`, `/render-progress`, `/render-recovery`, `/render-resume`, `/render-cancellation`, `/render-determinism`, `/render-profiling`, `/render-error-handling`, `/render-output-validation`.

Functions: schedule and execute jobs; render frames and sequences; composite layers; preview; cache; parallelize; report progress; recover interrupted jobs; validate output. Separate preview and final-quality settings.

## 6. GPU and hardware acceleration

`/gpu-acceleration`, `/gpu-detection`, `/gpu-memory`, `/gpu-rendering`, `/gpu-compositing`, `/gpu-effects`, `/gpu-decoding`, `/gpu-encoding`, `/cuda`, `/opencl`, `/vulkan`, `/metal`, `/directx`, `/nvenc`, `/nvdec`, `/quick-sync`, `/amf`, `/hardware-fallback`, `/gpu-benchmark`, `/gpu-optimization`.

Functions: detect device capabilities; manage GPU memory; accelerate decoding, encoding, effects and compositing; benchmark; provide safe fallback when hardware is unavailable or unsupported.

## 7. Frame processing and image engineering

`/frame-extraction`, `/frame-interpolation`, `/frame-duplication`, `/frame-dropping`, `/frame-blending`, `/frame-rate-conversion`, `/frame-sampling`, `/frame-buffer`, `/frame-pipeline`, `/frame-comparison`, `/frame-difference`, `/frame-analysis`, `/frame-correction`, `/frame-resampling`, `/frame-interlacing`, `/deinterlacing`, `/progressive-scan`, `/frame-synchronization`, `/frame-memory`, `/frame-validation`.

Functions: extract, sample, compare, correct and resample frames; manage buffers; handle interlaced/progressive media; convert frame rates; validate frame integrity.

## 8. Resolution and scaling

`/resolution-conversion`, `/upscaling`, `/downscaling`, `/super-resolution`, `/aspect-ratio`, `/auto-reframe`, `/smart-crop`, `/center-crop`, `/letterboxing`, `/pillarboxing`, `/pan-scan`, `/image-resampling`, `/scaling-filter`, `/pixel-aspect-ratio`, `/display-aspect-ratio`, `/resolution-validation`, `/portrait-conversion`, `/landscape-conversion`.

Functions: resize, crop, reframe and convert aspect ratios while preserving intended composition and avoiding unintended stretching.

## 9. Audio engineering

`/audio-engine`, `/audio-decode`, `/audio-encode`, `/audio-mix`, `/audio-master`, `/audio-normalize`, `/audio-limiter`, `/audio-compressor`, `/audio-equalizer`, `/audio-noise-reduction`, `/audio-denoise`, `/audio-gate`, `/audio-ducking`, `/audio-fade`, `/audio-crossfade`, `/audio-resampling`, `/audio-stereo`, `/audio-mono`, `/audio-surround`, `/audio-loudness`, `/audio-sync`, `/audio-time-stretch`, `/audio-pitch-shift`, `/audio-reverb`, `/audio-delay`, `/audio-waveform`, `/audio-spectrum`, `/audio-beat-detection`, `/audio-clipping-detection`, `/audio-channel-mapping`.

Functions: process dialogue, music and SFX; mix and master; normalize loudness; control dynamics; reduce noise; synchronize; analyze waveform/spectrum and manage channels.

## 10. Compositing and image processing engineering

`/compositing-engine`, `/layer-compositing`, `/alpha-compositing`, `/blend-modes`, `/mask-processing`, `/matte-generation`, `/chroma-key`, `/luma-key`, `/rotoscoping`, `/background-removal`, `/image-matting`, `/displacement-mapping`, `/color-space-conversion`, `/color-management`, `/image-filtering`, `/image-blending`, `/image-warping`, `/image-distortion`, `/image-stabilization`, `/image-restoration`, `/image-denoising`, `/image-sharpening`.

Functions: combine layers; process alpha; apply blend modes; create masks and mattes; key backgrounds; isolate subjects; warp, filter, stabilize and restore imagery.

## 11. Motion tracking and computer vision

`/motion-tracking`, `/point-tracking`, `/planar-tracking`, `/feature-tracking`, `/object-tracking`, `/face-tracking`, `/camera-tracking`, `/3d-camera-solve`, `/motion-estimation`, `/optical-flow`, `/motion-vectors`, `/video-stabilization`, `/rolling-shutter-correction`, `/perspective-correction`, `/lens-distortion-correction`, `/screen-replacement`, `/motion-data-export`, `/motion-data-import`.

Functions: estimate camera/object motion; track points and planes; calculate optical flow; stabilize; correct perspective/lens distortion; replace screens; import/export tracking data.

## 12. Color science and video signal processing

`/color-science`, `/color-grading-engine`, `/lut-processing`, `/lut-generation`, `/hdr-processing`, `/sdr-processing`, `/tone-mapping`, `/gamma-correction`, `/white-balance`, `/exposure-correction`, `/contrast-processing`, `/saturation-processing`, `/histogram-analysis`, `/waveform-analysis`, `/vectorscope-analysis`, `/rgb-parade`, `/yuv-processing`, `/rgb-processing`, `/rec709`, `/rec2020`, `/dci-p3`, `/aces`, `/color-consistency`.

Functions: manage color spaces, transfer functions, gamma, HDR/SDR, LUTs, exposure, scopes and shot consistency. Avoid accidental double transforms.

## 13. Synchronization and timing

`/av-sync`, `/timestamp-management`, `/pts-management`, `/dts-management`, `/timecode`, `/frame-timebase`, `/variable-frame-rate`, `/constant-frame-rate`, `/fps-conversion`, `/audio-drift-correction`, `/frame-sync`, `/multi-camera-sync`, `/time-remapping-engine`, `/slow-motion`, `/fast-motion`, `/speed-ramping`, `/freeze-frame`, `/reverse-playback`, `/looping`.

Functions: manage presentation/decode timestamps, timecode, timebases, variable and constant frame rates, drift, multicamera synchronization, speed changes and loops.

## 14. Quality and performance optimization

`/video-quality-analysis`, `/vmaf-analysis`, `/psnr-analysis`, `/ssim-analysis`, `/bitrate-analysis`, `/compression-analysis`, `/artifact-detection`, `/banding-detection`, `/blocking-detection`, `/blur-detection`, `/sharpness-analysis`, `/performance-profiling`, `/memory-profiling`, `/cpu-profiling`, `/gpu-profiling`, `/render-benchmark`, `/playback-optimization`, `/preview-optimization`, `/cache-optimization`, `/resource-management`.

Functions: measure perceptual and objective quality; detect compression defects; profile CPU/GPU/memory; optimize preview, cache and rendering.

## 15. Streaming and adaptive delivery

`/hls`, `/mpeg-dash`, `/adaptive-bitrate`, `/stream-packaging`, `/segment-encoding`, `/segment-muxing`, `/manifest-generation`, `/playlist-generation`, `/stream-validation`, `/stream-optimization`, `/cdn-optimization`, `/live-streaming`, `/low-latency-streaming`, `/video-delivery`.

Functions: package segmented streams, generate manifests/playlists, validate adaptive renditions and optimize delivery.

## 16. AI video engineering

`/ai-video-analysis`, `/scene-detection`, `/shot-detection`, `/scene-classification`, `/object-detection`, `/object-segmentation`, `/semantic-segmentation`, `/background-segmentation`, `/ai-roto`, `/ai-upscaling`, `/ai-denoising`, `/ai-frame-interpolation`, `/ai-slow-motion`, `/ai-stabilization`, `/ai-colorization`, `/ai-color-matching`, `/ai-face-enhancement`, `/ai-captioning`, `/ai-transcription`, `/ai-speaker-detection`, `/ai-highlight-detection`, `/ai-smart-reframe`, `/ai-audio-cleanup`, `/ai-media-search`, `/ai-edit-assistant`.

Functions: analyze and classify footage; detect scenes, shots, objects and speakers; segment; enhance; transcribe; caption; find highlights; reframe and assist editing. AI output must be reviewed for temporal consistency and visual errors.

## 17. Project architecture and interoperability

`/project-parser`, `/project-serializer`, `/project-migration`, `/project-recovery`, `/project-validation`, `/project-backup`, `/project-autosave`, `/project-versioning`, `/edl-import`, `/edl-export`, `/xml-import`, `/xml-export`, `/fcpxml`, `/otio`, `/aaf`, `/srt`, `/vtt`, `/ass-subtitles`, `/metadata-preservation`, `/asset-linking`.

Functions: parse, serialize, migrate, validate, recover and back up projects; import/export interchange formats; preserve metadata and asset links.

## 18. FFmpeg and media toolchain

`/ffmpeg`, `/ffprobe`, `/ffmpeg-filters`, `/ffmpeg-complex-filter`, `/ffmpeg-concat`, `/ffmpeg-overlay`, `/ffmpeg-scale`, `/ffmpeg-crop`, `/ffmpeg-trim`, `/ffmpeg-setpts`, `/ffmpeg-fps`, `/ffmpeg-loudnorm`, `/ffmpeg-amix`, `/ffmpeg-xfade`, `/ffmpeg-acrossfade`, `/ffmpeg-lut`, `/ffmpeg-subtitles`, `/ffmpeg-hardware`, `/ffmpeg-multipass`, `/ffmpeg-pipeline`, `/ffmpeg-debugging`, `/ffmpeg-optimization`.

Functions: probe media; build filter graphs; concatenate; overlay; scale/crop/trim; alter timestamps; convert frame rates; normalize/mix audio; create transitions; apply LUTs; subtitle; configure hardware and debug commands.

## 19. Testing and quality assurance

`/video-test`, `/render-test`, `/timeline-test`, `/codec-test`, `/format-test`, `/audio-test`, `/sync-test`, `/frame-test`, `/playback-test`, `/gpu-test`, `/memory-test`, `/performance-test`, `/regression-test`, `/visual-regression`, `/export-validation`, `/corruption-detection`, `/black-frame-detection`, `/freeze-frame-detection`, `/audio-silence-detection`, `/quality-report`.

Functions: test timeline logic, rendering, codecs, formats, audio sync, frames, playback, hardware, memory, performance and regressions. Detect corruption, unintended black/frozen frames and silence.

## 20. Professional delivery and export

`/export-engine`, `/export-preset`, `/export-profile`, `/export-batch`, `/export-multiple-formats`, `/export-platform`, `/export-youtube`, `/export-tiktok`, `/export-instagram`, `/export-facebook`, `/export-alpha`, `/export-master`, `/export-proxy`, `/export-stems`, `/export-subtitles`, `/export-metadata`, `/export-validation`, `/export-resume`, `/export-automation`.

Functions: configure profiles, batch export, create platform variants, preserve alpha, export masters/proxies/stems/subtitles, validate and resume jobs.

## 21. Technology reference

- FFmpeg / FFprobe — media probing, decoding, encoding, filtering, muxing and export.
- Remotion — React-based programmatic composition and rendering.
- WebCodecs — browser-native audio/video encoding and decoding APIs.
- WebGL / WebGPU — GPU image processing, shaders and compositing.
- OpenCV — computer vision, tracking, image processing and stabilization.
- OpenTimelineIO — timeline interchange and editorial metadata.
- PyTorch — machine-learning models for segmentation, enhancement and vision tasks.

## 22. Engineering principles

- Keep timeline time/frame math deterministic.
- Separate media metadata from project-edit decisions.
- Use proxies for responsive editing where needed.
- Keep preview and final-render quality settings separate.
- Make rendering resumable, observable and cancellable.
- Validate codecs, pixel formats, alpha, frame rate, color space and audio layout.
- Use GPU acceleration only when supported and retain a fallback path.
- Avoid unnecessary re-encoding and generation loss.
- Inspect actual rendered frames and audio.
