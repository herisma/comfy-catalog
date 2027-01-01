# ComfyUI 모델·커스텀노드 카탈로그 (RTX 4080 16GB)

기준 하드웨어: RTX 4080 16GB, RAM 64GB · 마지막 갱신: 2027-01-01

Claude/GPT 등 에이전트는 ComfyUI 작업 전에 이 파일과 `catalog.json`을 먼저 읽고, 작업에 맞는 모델·노드를 여기서 고를 것. 규칙은 `AGENTS.md` 참조.

## 작업별 빠른 찾기

- `t2v`: MiniMax H3 pruned W4A8 + Qwen3-VL-4B INT4 encoder, Wan 2.2 TI2V-5B, Wan 2.2 A14B GGUF Q4/Q6, Wan2.2-T2V-14B LightX2V 4-step baked GGUF, LTX-2.x distilled FP8, MAGI-2 (ComfyUI QTIP-1.5-Mix), Pika H3 Flex Turbo Mini LoRA
- `i2v`: MiniMax H3 pruned W4A8 + Qwen3-VL-4B INT4 encoder, Wan 2.2 TI2V-5B, Wan 2.2 A14B GGUF Q4/Q6, LTX-2.x distilled FP8, FramePack, MAGI-2 (ComfyUI QTIP-1.5-Mix)
- `ref2va`: MiniMax H3 pruned W4A8 + Qwen3-VL-4B INT4 encoder, DaSiWa GXS3 v6 / v6 Turbo, MiniMax-H3 FITQ compact, MAGI-2 (ComfyUI QTIP-1.5-Mix), EverWorld-Omni v1.0.1 pruned Turbo, Pika H3 Flex, DopeRef, WAS Singularity V3 LoRA, H3 Vanish Anything, Alissonerdx LMS Repair + Motion Transfer v2.0, ProxyEditor, MiniMaxH3-Studio 1.5.0, H3MD Director, H3 Continuity Studio v3.0.0
- `long-video`: FramePack, MiniMaxH3-Studio 1.5.0, ComfyUI-H3-Multishot v2.7.2, H3MD Director, ComfyUI-MiniMaxH3-PrefixStream v2.8.3, H3 Continuity Studio v3.0.0, H3 Motion Context v1.0.0 + PM GOAT Director 1.0.2, ComfyUI-H3-Continuum v4.0.0, Bravikron H3 Director 0.13 beta
- `lipsync`: MiniMax H3 pruned W4A8 + Qwen3-VL-4B INT4 encoder, H3 Motion Context v1.0.0 + PM GOAT Director 1.0.2, Bravikron H3 Director 0.13 beta
- `character-consistency`: DopeRef
- `anime`: H3 Anim2D Motion V1 LoRA, Anima 2B
- `cleanup`: H3 Vanish Anything
- `depth`: PixRenderer 5B, H3Depth
- `motion-transfer`: Alissonerdx LMS Repair + Motion Transfer v2.0
- `upscale`: Temporal Latent Upscaler v3, ObsSplat, SeedVR2, ComfyUI-Lokken VideoTools V2, ComfyUI core RAVU 2x upscaler
- `transparent-png`: Anima 2B, MOSS-Image 5B, Qwen-Image-2.1
- `image-edit`: Ideogram 4.6

## video-model

- **MiniMax H3 pruned W4A8 + Qwen3-VL-4B INT4 encoder** (checkpoint + small text encoder) — 바로 가능 · 베이스: MiniMax H3 FL2VA/Ref2VA pruned · 설정: W4A8 ~12.5GB + encoder ~2.8GB; first pass 832x480; native 4-15s 24fps stereo audio; dialogue <d>[Korean]...</d> with speaker id · 주의: 4080 기본 조합. 768p 풀해상도 장시간은 VRAM 먼저 막힘; 0.4MP 후 업스케일 권장 · 라이선스: MiniMax H3 license (Korea excluded; user has individual permission) · https://huggingface.co/OrientLuna/MiniMini-H3-Regen2K
- **Wan 2.2 TI2V-5B** (checkpoint) — 바로 가능 · 설정: 720p 24fps, 12-16GB 범위 · 주의: 라이선스 깨끗한 실사용 베이스 · 라이선스: Apache-2.0 · https://studio.pardesco.com/resources/local-ai-video-generator
- **Wan 2.2 A14B GGUF Q4/Q6** (GGUF checkpoint) — 양자화·오프로드로 가능(느림) · 베이스: Wan 2.2 A14B · 설정: GGUF Q4/Q6 + block swap; 720p 81f 기준선 · 주의: FP8 전문가 파일 14GB급은 16GB에서 오프로드 없이는 OOM 가능 · 라이선스: Apache-2.0 · https://studio.pardesco.com/resources/local-ai-video-generator
- **Wan2.2-T2V-14B LightX2V 4-step baked GGUF** (GGUF checkpoint) — 바로 가능 · 베이스: Wan 2.2 T2V 14B · 설정: 전문가당 8.14GiB; 4스텝 증류 베이크, 가속 LoRA 불필요; 4070Ti 832x480 peak ~9.85GiB 저자 실측 · 라이선스: Apache-2.0 · https://huggingface.co/jstarks/Wan2.2-T2V-14B-4070Ti-Weight-Space-Programming
- **LTX-2.x distilled FP8** (checkpoint) — 양자화·오프로드로 가능(느림) · 베이스: LTX-2.x · 설정: distilled FP8 + dynamic loading; RAM 많이 사용 · 주의: NVFP4판은 Blackwell 전용이라 4080 무관, 쓰지 말 것 · 라이선스: 연매출 $10M 미만 상업 무료 조건 · https://studio.pardesco.com/resources/local-ai-video-generator
- **FramePack** (app / model) — 바로 가능 · 설정: 섹션 단위 이어 생성; 60s 공식 예시, 슬라이더 120s; 최소 6GB · 주의: I2V 전용, 오디오 없음, 길수록 드리프트 · 라이선스: 확인 필요 · https://github.com/lllyasviel/FramePack
- **MiniMini-H3-Realita-4-bit** (W4A8 checkpoint) — 바로 가능 · 베이스: MiniMax H3 FL2VA (SenseNova Realita) · 설정: 11.68GiB; 5060Ti 16GB 832x480 124f 20스텝 peak 12.19GiB 저자 실측; OrbitX2V 로더 워크플로 480p/768p · 주의: 실행 미검증(JSON 파싱만) · 라이선스: MiniMax H3 license (Korea excluded; user has individual permission) · https://huggingface.co/OrientLuna/MiniMini-H3-Realita-4-bit
- **DaSiWa GXS3 v6 / v6 Turbo** (merged checkpoint (w4a8/w6a8/int8_convrot)) — 양자화·오프로드로 가능(느림) · 베이스: MiniMax H3 · 설정: 4080은 w4a8부터; 비증류 20-25스텝, Turbo 8스텝 내장 · 주의: VRAM 실측 미확인; Turbo 체크포인트에 turbo LoRA 중복 금지 · 라이선스: MiniMax H3 license (Korea excluded; user has individual permission) · https://civitai.com/models/2877206
- **MiniMax-H3 FITQ compact** (quantized checkpoint) — 바로 가능 · 베이스: MiniMax H3 · 설정: DiT 10.98GiB; 768x512 73f 20스텝 peak 11.76GiB 저자 벤치; ComfyUI-FITQ 노드 필요 · 주의: GGUF Q4 대비 ~2배 속도 주장(저자) · 라이선스: MiniMax H3 license (Korea excluded; user has individual permission) · https://huggingface.co/IHaBiS/MiniMax-H3-FITQ
- **MAGI-2 (ComfyUI QTIP-1.5-Mix)** (NVMe-streaming quantized checkpoint) — 4080 불가 · 베이스: MAGI-2 482B MoE · 설정: 105GiB + 인코더/디코더 ~20GB, NVMe 150GB 여유; 640x352 16스텝 또는 DMD2 6스텝 · 주의: 4080에서 스트리밍은 되나 극도로 느림+비상업 라이선스. 실전 투입 금지, 테스트용만. I2V 품질은 오픈웨이트 최상위 · 라이선스: MAGI Community License (non-commercial) · https://github.com/alisson-anjos/MAGI-2-ComfyUI
- **EverWorld-Omni v1.0.1 pruned Turbo** (merged checkpoint INT8) — 4080 불가 · 베이스: MiniMax H3 33B · 설정: pruned 19.68GiB, resident 19.64GiB · 주의: 16GB 상주 불가, 오프로드 미검증. W4급 양자화 나오면 재확인 · 라이선스: MiniMax H3 license (Korea excluded; user has individual permission) · https://huggingface.co/EverWorld/EverWorld-Omni-1.0-ComfyUI

## lora

- **Pika H3 Flex** (LoRA weights ~1.96GB each) — 바로 가능 · 베이스: MiniMax H3 FL2VA / Ref2VA · 설정: 6스텝 증류; FL2VA판과 Ref2VA판 별도 · 주의: 이미 증류됨 — Turbo 등 가속 LoRA 겹치면 출력 깨짐 · 라이선스: MiniMax H3 license (Korea excluded; user has individual permission) · https://huggingface.co/Pika-Labs/Pika-H3-Flex
- **Pika H3 Flex Turbo Mini LoRA** (LoRA weights 61/122MB) — 바로 가능 · 베이스: MiniMax H3 FL2VA pruned W4A8 · 설정: 8스텝, CFG1, res_multistep/simple, shift 영상6/오디오3, 32배수 해상도 · 주의: T2V만 검증, Ref2VA 불가. 속도보다 용량/로딩 절감 · 라이선스: MiniMax H3 license (Korea excluded; user has individual permission) · https://civitai.com/models/3100251
- **anyMODE FL2VA 8-step Turbo v3.6 soup3** (LoRA weights 677MB) — 양자화·오프로드로 가능(느림) · 베이스: MiniMax H3 FL2VA pruned int8 · 설정: 8스텝 CFG1 shift 6/3; 480p~1344x768 73~124f 테스트 표기 · 주의: FL2VA 전용, turbo LoRA는 한 번에 하나만 · 라이선스: MiniMax H3 license (Korea excluded; user has individual permission) · https://huggingface.co/anyMODE/minimax-h3-fl2va-turbo-8step
- **H3 Anim2D Motion V1 LoRA** (LoRA weights (attention-only r12)) — 바로 가능 · 베이스: MiniMax H3 FL2VA INT8 · 설정: 768p 타겟; bypass 로더; end_sigma 0.75에서 2D 모션 최대 · 주의: FL2VA용이라 Ref2VA 캐릭터 시트/구조화 대사 불가. 스쿼시/스미어 판정용 · 라이선스: MiniMax H3 license (Korea excluded; user has individual permission) · https://huggingface.co/kentskooking/MiniMax-H3-Motion-LoRAs
- **DopeRef** (LoRA diff 3.95GB) — 양자화·오프로드로 가능(느림) · 베이스: MiniMax H3 pruned FL2VA int8/bf16 · 설정: FL2VA에 Ref2VA 참조 기능 추가; 832x480 검증 · 주의: W4A8 베이스 미검증 · 라이선스: MiniMax H3 license (Korea excluded; user has individual permission) · https://huggingface.co/CCP6/DopeRef
- **WAS Singularity V3 LoRA** (LoRA weights r16 155MB) — 바로 가능 · 베이스: MiniMax H3 Ref2VA int8 · 설정: 가볍게 얹는 병합모델 LoRA판 · 주의: 모션/미감 상승, 참조 일관성 하락 경향. 캐릭터 고정 작업엔 비추천 · 라이선스: MiniMax H3 license (Korea excluded; user has individual permission) · https://huggingface.co/WAS/Minimax-h3_Singularity_v3_lora
- **H3 Vanish Anything** (LoRA weights) — 양자화·오프로드로 가능(느림) · 베이스: MiniMax H3 Ref2VA · 설정: 텍스트 지시로 객체 제거, 마스크 불필요; 강도 1.6(짙은 연기 2.0), 672x384~1024x576 39/73f, 12스텝 프리뷰→25스텝 · 주의: 저자는 96GB만 테스트, int8/W4A8 교체 미검증. 1024x576 위 도트 패턴 가능 · 라이선스: MiniMax H3 license (Korea excluded; user has individual permission) · https://huggingface.co/subash/H3-Vanish-Anything
- **Alissonerdx LMS Repair + Motion Transfer v2.0** (LoRA weights 106/61MB + 395MB) — 양자화·오프로드로 가능(느림) · 베이스: MiniMax H3 Ref2VA + Pika 6스텝 · 설정: CFG1 강도1.0; LMS는 코어 노드만, Motion Transfer는 TARA-H3 타이밍+KJNodes/VHS/RMBG 필요 · 주의: 베이스 pruned int8이라 RAM 스트리밍 전제, 16GB 실측 없음 · 라이선스: MiniMax H3 license (Korea excluded; user has individual permission) · https://huggingface.co/Alissonerdx/Minimax-H3-ComfyUI
- **ProxyEditor** (LoRA rank32 591.6MiB + early-step node) — 양자화·오프로드로 가능(느림) · 베이스: MiniMax H3 Ref2VA pruned INT8 · 설정: 3D 프록시를 20스텝 중 첫 5스텝 조건으로; 960x544 24fps · 주의: Stage1 프록시에 코딩 에이전트 API 필요. W4A8 베이스 미검증, 공식 워크플로 없음 · 라이선스: code Apache-2.0; MiniMax H3 license (Korea excluded; user has individual permission) · https://huggingface.co/zyh200727/ProxyEditor

## custom-node

- **MiniMaxH3-Studio 1.5.0** (ComfyUI custom node pack (sidebar + 30 canvas nodes)) — 양자화·오프로드로 가능(느림) · 베이스: MiniMax H3 (quantized base) · 설정: 자기 영상 끝에서 이어 생성; 클립 사이 80f 생성 전환 · 주의: Windows는 FFmpeg 8.1.3 BtbN 빌드로 미디어 도구 재설정 필수(1.4.9 빌드 거부) · 라이선스: MiniMax H3 license (Korea excluded; user has individual permission) · https://github.com/rookiestar28/MiniMaxH3-Studio
- **ComfyUI-H3-Multishot v2.7.2** (ComfyUI custom node pack) — 바로 가능 · 베이스: MiniMax H3 FL2VA (권장) · 설정: CORE 워크플로; 832x480, frames_per_shot 192(검증)~243(실전), 14스텝 euler/beta, continuity first_frame, H3ChainNormalize flatten · 주의: v2.7.0/2.7.1은 Manager 설치 불가 — v2.7.2 사용. 샷 첫 1초는 리플레이 구간이라 대사 금지, 대사+4초<=샷길이 · 라이선스: MiniMax H3 license (Korea excluded; user has individual permission) · https://comfy.icu/extension/jlucasmcrell__ComfyUI-H3-Multishot
- **H3MD Director** (ComfyUI custom node pack) — 양자화·오프로드로 가능(느림) · 베이스: MiniMax H3 · 설정: 15초 블록 체이닝으로 1080p 2-3분; 샷별 프롬프트/레퍼런스/LoRA, 구간 재렌더 · 주의: 최소 VRAM 16GB 권장 24GB+. 5090에서 2분20초가 2시간18분 — 4080은 해상도 낮춰야 함 · 라이선스: MiniMax H3 license (Korea excluded; user has individual permission) · https://github.com/1113800942/comfy-h3md-director
- **ComfyUI-MiniMaxH3-PrefixStream v2.8.3** (ComfyUI custom node pack) — 양자화·오프로드로 가능(느림) · 베이스: MiniMax H3 · 설정: 60초+ 롱테이크; 16GB 사례 640x448 Pika Flex 65초 원테이크(5070Ti) · 주의: 예제 워크플로 기본 bf16 — 양자화 본체+작은 인코더로 교체 필요. KJNodes/VHS/layerstyle 필요 · 라이선스: MiniMax H3 license (Korea excluded; user has individual permission) · https://github.com/knoic/ComfyUI-MiniMaxH3-PrefixStream
- **H3 Continuity Studio v3.0.0** (ComfyUI custom node pack) — 바로 가능 · 베이스: MiniMax H3 (existing quantized setup) · 설정: Expanded Timeline, Ref2VA zero-time edit bridge, keep_seeds 일괄 재렌더 · 주의: KJNodes + taeh3_full.safetensors 추가 필요 · 라이선스: MIT (node); MiniMax H3 license (Korea excluded; user has individual permission) · https://github.com/KadoBOT/ComfyUI-H3-Continuity-Studio/releases/tag/v3
- **H3 Motion Context v1.0.0 + PM GOAT Director 1.0.2** (ComfyUI custom node pack (Nexus one-node)) — 바로 가능 · 베이스: MiniMax H3 quantized · 설정: 체인/테이크/업스케일/48fps 보간; 16GB 프로필은 디코드 전 모델 언로드 · 주의: v0.9 노드 삭제 후 재배선; Nexus 패널은 클래식 UI 필요(Nodes 2.0 일부 불가); Story 로컬 LLM은 Basalt와 VRAM 충돌 주의 · 라이선스: MiniMax H3 license (Korea excluded; user has individual permission) · https://github.com/NikoDemon80/ComfyUI-H3-Motion-Context
- **ComfyUI-H3-Continuum v4.0.0** (ComfyUI custom node pack) — 바로 가능 · 베이스: MiniMax H3 · 설정: Take 보호, 외부 시드 연속, Accelerator 지원; Standard 512x288 20스텝/Pika 6스텝/Accelerator 704x416 8스텝 · 주의: 5060Ti 16GB 저자 검증 · 라이선스: MIT (node); MiniMax H3 license (Korea excluded; user has individual permission) · https://github.com/ukr8b3g-cmyk/ComfyUI-H3-Continuum
- **Bravikron H3 Director 0.13 beta** (ComfyUI custom node pack (single window)) — 바로 가능 · 베이스: MiniMax H3 + Pika · 설정: 자기 음성 립싱크, Continue/Join; 16GB Pika 10초 Medium 7:46 Large 20:27 저자 보고 · 주의: 베타, 테스트 환경 좁음 — 별도 설치 시험 권장 · 라이선스: MIT (node); MiniMax H3 license (Korea excluded; user has individual permission) · https://civitai.com/models/3096020/bravikron-h3-director
- **MiniMax H3 Accelerator v1.1.0** (ComfyUI custom node (Forecast+Cache)) — 바로 가능 · 베이스: MiniMax H3 · 설정: 8스텝 이상에서 의미; 저자 벤치 T2V 20스텝 1.81x, Ref2VA 최대 3.21x · 주의: 6스텝 이하 forecast 꺼짐 — Pika Flex 6스텝 조합과 안 맞음 · 라이선스: MiniMax H3 license (Korea excluded; user has individual permission) · https://github.com/skolastick/ComfyUI-MiniMaxH3-Accelerator
- **ComfyUI-OrbitX2V v0.8.0** (ComfyUI custom node pack (loader/streaming)) — 바로 가능 · 베이스: MiniMax H3 / Wan · 설정: 블록 스트리밍 10GB 검증, FastVAE 디코드 · 주의: 1.70x 가속은 RTX50 SageFP8 한정 — 4080은 step_cache/FastVAE 범위만 · 라이선스: MiniMax H3 license (Korea excluded; user has individual permission) · https://github.com/OrientLuna/ComfyUI-OrbitX2V
- **ComfyUI-Mie-Tela (Tela runtime)** (ComfyUI custom node pack + runtime) — 바로 가능 · 베이스: MiniMax H3 FL2VA/Ref2VA + Pika · 설정: 저해상도 시작→목표 해상도 spectral tracing; 5080 16GB 73f -14% 저자 벤치; RefMod/Frame Pins 워크플로 · 주의: 플러그인 0.23.0 + Tela 런타임 v0.5.24 필요 · 라이선스: MiniMax H3 license (Korea excluded; user has individual permission) · https://github.com/MieMieeeee/ComfyUI-Mie-Tela

## vfx

- **PixRenderer 5B** (checkpoint) — 4080 불가 · 베이스: Wan2.2-TI2V-5B · 설정: 그레이박스/뎁스/스켈레톤 구조영상→완성영상 · 주의: 스트리밍판도 24GB 요구 peak 21.34GiB. 양자화판 나오면 재확인 · 라이선스: Apache-2.0 · https://huggingface.co/Enderfga/PixRenderer
- **H3Depth** (LoRA rank128 + depth head, ComfyUI app/nodes) — 바로 가능 · 베이스: MiniMax H3 Ref2VA 21GB + video VAE 5.2GB · 설정: 1스텝 영상 뎁스 16비트 단일 스케일; 저자 실측 4080+RAM64 1024x576 약 1fps; 텍스트 인코더 불필요 · 주의: 합성용 뎁스 패스 최적 · 라이선스: GPL-3.0 (node); MiniMax H3 license (Korea excluded; user has individual permission) · https://huggingface.co/Rowan3D/H3Depth
- **ComfyUI-CustomNodePacks (Code2Collapse)** (ComfyUI custom node pack (CPU 중심)) — 바로 가능 · 설정: auto_clean_plate, Mask Matting RAM 절감, Fluid Shot Encoder, Film Grain 9룩, Mask Refiner · 주의: 실험적 팩 — 실전 전 검증. 일부 백엔드(RMBG-2.0 등) 비상업 라이선스 · 라이선스: mixed / some non-commercial · https://github.com/Code2Collapse/ComfyUI-CustomNodePacks
- **Temporal Latent Upscaler v3** (ComfyUI node pack + checkpoint) — 바로 가능 · 베이스: MiniMax H3 Hybrid-DMAD int8 · 설정: latent 2차 패스 1-2스텝으로 모션 번짐 복구; 4060 8GB 기준 표 · 주의: V3 체크포인트/Sol VAE/오디오 VAE 별도. 실행 미검증 · 라이선스: MiniMax H3 license (Korea excluded; user has individual permission) · https://github.com/HyRo34/Minimax-H3-Temporal-Latent-Upscaler
- **MiniMax-H3 CrispVAE v0.3.0** (VAE (native INT8 ConvRot, enc+dec 2.23GiB)) — 미검증 · 베이스: MiniMax H3 · 설정: 5090 1280x736 15초 디코드 15.03→6.02초 · 주의: peak 추가 VRAM 5.8GiB로 스톡 3.4GiB보다 큼 — 4080 긴 클립/고해상도 OOM 위험, 짧은 클립부터. 룩이 스톡과 다름 · 라이선스: MiniMax H3 license (Korea excluded; user has individual permission) · https://huggingface.co/indhic-ai/MiniMax-H3-CrispVAE

## image-model

- **Ideogram 4.6** (checkpoint (int8 ~20GB / GGUF Q4)) — 양자화·오프로드로 가능(느림) · 설정: 멀티 레퍼런스 편집; 포즈 스켈레톤을 레퍼런스로 넣어 포즈 제어; 4뷰 캐릭터 시트 제작 · 주의: 4080은 GGUF Q4+오프로드. 시트 9뷰 몰면 품질 하락, 4뷰 적당 · 라이선스: 확인 필요 · https://docs.comfy.org/changelog
- **Anima 2B** (checkpoint ~5.7GB total) — 바로 가능 · 설정: 애니/LoRA 생태계; alpha LoRA+RGBA VAE로 투명 PNG, 커스텀 노드 불필요 · 주의: 비상업 라이선스 · 라이선스: non-commercial · https://huggingface.co/circlestone-labs/Anima
- **MOSS-Image 5B** (checkpoint) — 바로 가능 · 설정: 장면 구성/편집; Alpha LoRA RGBA proof-of-concept · 주의: 투명 출력은 PoC 단계 · 라이선스: 확인 필요 · https://huggingface.co/Comfy-Org/MOSS-Image
- **Qwen-Image-2.1** (checkpoint INT8) — 바로 가능 · 설정: 네이티브 RGBA VAE 투명 PNG; INT8 4080 적합 · 주의: 연구/비상업 라이선스 · 라이선스: research / non-commercial · https://huggingface.co/Comfy-Org/Qwen-Image-2.1

## upscale-interp

- **ObsSplat** (model 77MiB + ComfyUI nodes) — 바로 가능 · 설정: 업스케일 x2~x8 + 보간 최대 x8 동시; 832x480 x2=1664x960 · 주의: 고정 배율. 빠른 확인용, 최종본은 SeedVR2 · 라이선스: Apache-2.0 · https://github.com/latrixlabs/obs-splat
- **SeedVR2** (model + ComfyUI nodes) — 양자화·오프로드로 가능(느림) · 설정: 목표 해상도 자유; 832x480→1920x1080 · 주의: 품질 최고이나 무겁고 느림. 최종본 전용 · 라이선스: 확인 필요 · https://huggingface.co/Comfy-Org/SeedVR2
- **ComfyUI-Lokken VideoTools V2** (ComfyUI custom node) — 바로 가능 · 설정: RTX Super Resolution 최대 4x, RTX FrameGen 2~8x (RTX40+), RIFE 4.25, NVENC H.264 · 주의: 프레임 그룹 처리로 메모리 절약 · 라이선스: GPL-3.0 · https://github.com/LordLocksley/ComfyUI-Lokken-VideoTools
- **ComfyUI core RAVU 2x upscaler** (core node / resize method) — 바로 가능 · 설정: mpv 엣지 적응형 업스케일러, 다운로드 없음 · 주의: v0.50.0 미포함, 다음 릴리스부터. 복원 모델 아님(디테일 생성 안 함) · 라이선스: ComfyUI core · https://comfyui-wiki.com/en/news/2026-12-26-comfyui-ravu

## training

- **ZenTrainer** (ComfyUI LoRA trainer) — 미검증 · 베이스: FLUX/Qwen/Z-Image/MiniMax H3 · 설정: ComfyUI 내 학습+실시간 프리뷰; H3 베이스 학습 LoRA는 H3에서 바로 사용 · 주의: LoRA는 베이스 아키텍처 종속 — 다른 베이스용은 데이터셋 재활용해 재학습. H3 학습은 4080에서 무거움, 짧은 클립/저해상도부터 · 라이선스: 확인 필요 · https://github.com/Nynxz/ZenTrainer

## core

- **ComfyUI v0.50.0 + ForecastCache** (core release + Kijai experimental node) — 바로 가능 · 베이스: MiniMax H3 등 · 설정: ForecastCache 기본 reuse 0.2/start 0.15/end 0.9/max_skip 2; H3 오디오/영상 분리 판정 · 주의: max_skip 2 초과 움직임 뭉개짐. Turbo 6-8스텝과 겹친 이득 미검증. /api 접두사 없는 경로 deprecation · 라이선스: ComfyUI core · https://docs.comfy.org/changelog
- **LiteCa** (ComfyUI acceleration node (no deps)) — 바로 가능 · 설정: LoRA 로더 뒤 샘플러 앞; 16GB는 cache_device=system memory; 4090 8스텝 터보 108→67초 저자 실측 · 주의: 공식 예제는 Qwen-Image용뿐, H3 예제 없음 · 라이선스: 확인 필요 · https://github.com/WASasquatch/liteca-comfyui
