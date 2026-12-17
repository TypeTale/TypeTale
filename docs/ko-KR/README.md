# ✨ TypeTale ✨

[简体中文](../../README.md) · [繁體中文](../zh-Hant/README.md) · [English](../en-US/README.md) · [日本語](../ja-JP/README.md) · **한국어** · [Español](../es-ES/README.md)<br>
[Português](../pt-BR/README.md) · [Tiếng Việt](../vi-VN/README.md) · [Français](../fr-FR/README.md) · [Deutsch](../de-DE/README.md) · [Bahasa Indonesia](../id-ID/README.md) · [Русский](../ru-RU/README.md)

[TypeTale](https://typetale.top/)은 모션 코믹스, 숏드라마, 영화, 소설 홍보 영상을 만들 수 있는 완전 무료 AI 영상 제작 프로그램입니다.

소설이나 대본을 컷으로 나누고 이미지와 영상을 한꺼번에 생성한 뒤 인물별로 목소리를 입혀 보세요. 젠잉(剪映) 프로젝트로 내보내 편집을 이어 가거나 사용자 지정 보기로 작업 공간을 꾸밀 수 있습니다.

🎉 TypeTale은 현재 **완전 무료**입니다. 기존 기능과 앞으로 추가될 기본 기능은 **영구 무료**로 제공합니다.

## ⚡ [TypeTale 크레딧 플랫폼](https://zizidonghua.com/)

언어, 이미지, 영상 분야의 저렴한 모델을 한곳에서 선택할 수 있습니다. 소설 한 장을 콘티로 만들고 인물을 디자인한 다음 첫 장면에 움직임을 더해 보세요.

| 종류 | 모델 예시 | 활용 예시 |
| --- | --- | --- |
| 언어 | DeepSeek V4 Flash · Qwen3.8 Omni Flash | 대본 각색, 컷 구성, 프롬프트 작성 |
| 이미지 | Qwen Image 2.0 Pro · MiniMax H3 | 인물과 배경 디자인, 콘티 이미지 생성 |
| 영상 | Seedance 2.5 · HappyWan · Wan 2.7 | 텍스트나 이미지로 영상 생성, 첫 프레임과 마지막 프레임 지정 |

[모델 및 현재 요금 보기](https://zizidonghua.com/pricing) · 클라우드 모델은 선택 사항이며 모델과 설정에 따라 사용량만큼 요금이 부과됩니다.

## 🚀 시작하기

- [TypeTale 다운로드](https://typetale.top/) · Windows 또는 Apple M 시리즈 칩을 탑재한 Mac
- [OmniBoard 열기](https://omniboard.tv/) · 브라우저에서 같은 캔버스를 이어서 편집할 수 있습니다.
- **설정 → 일반 → 언어**에서 **한국어**를 선택하세요. [언어 팩 다운로드](../../locales/README.md)<br>
  `软件设置 → 基础设置 → 界面语言 → 한국어`

💡 [문제 또는 제안 등록](https://github.com/TypeTale/TypeTale/issues) · [QQ 채널 참여](https://pd.qq.com/g/pd97018963)

## 🌟 주요 기능

### 🤖 AI 도구 및 연동

- **Stable Diffusion WebUI, ComfyUI, Midjourney, Nano Banana, Qwen, Wan, Veo 3, Sora 2** · 모델에 따라 텍스트, 이미지 또는 첫 프레임과 마지막 프레임으로 이미지와 영상을 생성합니다.
- **Edge TTS, GPT-SoVITS, IndexTTS2** · 내레이션과 인물 목소리를 생성합니다.
- **Alibaba Cloud, SiliconFlow, DeepSeek, OpenAI, Gemini, Claude** · 언어 및 비전 모델로 대본을 쓰고 이미지를 분석합니다. 사용자 지정 서비스나 중계 플랫폼도 연결할 수 있습니다.

로컬 AI 통합 패키지 또는 算力云과 仙宫云의 사전 구성 이미지를 사용할 수 있습니다. Python 플러그인으로 모델 화면과 생성 로직을 만들고 ComfyUI 노드로 이미지 및 영상 서비스를 추가하세요.

### 🎬 대본부터 완성 영상까지

1. **컷 구성.** 대화로 글을 늘리거나 줄이고 표현을 다듬습니다. 인기 영상의 구성을 활용해 자동으로 컷을 나누고 직접 또는 AI로 순서를 바꿉니다.
2. **이야기 구성.** 줄거리와 인물을 추출하고 원하는 문체로 고칩니다. 참고 이미지에서 추출한 프롬프트와 대본, 인물 설정을 바탕으로 각 컷을 설계합니다.
3. **영상과 음성 생성.** 이미지, 영상, 첫 프레임, 마지막 프레임의 프롬프트를 따로 지정합니다. 대사 길이에 맞춰 영상을 생성하고 로컬 또는 클라우드에서 만든 음성과 입 모양을 동기화합니다.
4. **젠잉으로 내보내기.** 키프레임과 컷 효과가 포함된 프로젝트를 일괄 내보내고 템플릿으로 자막과 워터마크를 설정합니다.

### 🔧 맞춤 워크플로

단계를 드래그해 배치하고 조건 분기를 추가한 뒤 자주 쓰는 작업 순서를 템플릿으로 저장하세요.

### 🤖 TypeTale Agent

원하는 결과를 설명하면 도우미가 필요한 도구를 골라 글을 다듬고 프롬프트와 이미지를 만들며 연출 아이디어를 제안합니다.

### 📚 소재 라이브러리

인기 소설 홍보 영상, 수천 가지 이미지 태그, Midjourney 참고 이미지, 인물 템플릿, 음색, 상황별 프롬프트와 도입부 예시를 찾아보세요.

### 🧠 개인 지식 베이스

글과 프롬프트, 이미지, 영상을 자동 저장합니다. 유사 이미지를 검색하고 외부 파일이나 프로젝트 소재를 즐겨찾기에 추가해 컷으로 끌어 놓으세요.

## 💻 시스템 요구 사항

Windows 또는 Apple M 시리즈 칩이 탑재된 Mac을 지원하며 메모리는 8 GB 이상을 권장합니다. 일부 로컬 AI 기능에만 호환 GPU가 필요합니다.

[📘 기능 가이드 보기(중국어)](https://wcnzyhmsp2tw.feishu.cn/wiki/FwqMwdBgni0aKDkxY6rcEdaWnjc)

![TypeTale 화면 1](https://github.com/user-attachments/assets/c110bf73-56ad-4883-bced-181723c837ec)

![TypeTale 화면 2](https://github.com/user-attachments/assets/784c9b61-3ea9-4b31-b2da-e545a61a537d)

![TypeTale 화면 3](https://github.com/user-attachments/assets/d3989645-b12c-49f5-adaf-734996b493bd)

![TypeTale 화면 4](https://github.com/user-attachments/assets/a5b08960-9fb8-4c60-82df-fddf477ee03b)

![TypeTale 화면 5](https://github.com/user-attachments/assets/7226e367-3b3f-4e16-851b-de87fe196ca2)

![TypeTale 화면 6](https://github.com/user-attachments/assets/267079bc-3752-4199-99f5-c007f39f739f)

![TypeTale 화면 7](https://github.com/user-attachments/assets/d8ea5d5d-325b-4e84-963f-f19cf9c70dbe)

## 👋 개발사 소개

TypeTale과 OmniBoard는 杭州字字动画科技有限公司가 개발했으며 데이터를 공유합니다. 같은 계정으로 로그인하면 데스크톱과 브라우저에서 동일한 캔버스 프로젝트를 편집할 수 있습니다.

- [**TypeTale**](https://typetale.top/)은 영상 일괄 제작을 위한 무료 데스크톱 앱입니다. 모션 코믹스 저작권 신청과 유통도 지원합니다.
- [**OmniBoard**](https://omniboard.tv/)는 컷을 세밀하게 조정하고 여러 사람이 함께 작업할 수 있는 웹 기반 무한 캔버스입니다.

## 업데이트 내역

- **[9.1.103](./CHANGELOG.md#v91103)** · HappyWan 모델, 자동 모델 선택, 미디어 기반 프로젝트 생성을 지원합니다.
- **[9.1.88](./CHANGELOG.md#v9188)** · 사용자 지정 보기 마켓, MP4 직접 내보내기, 언어 팩을 추가했습니다.
- **[9.1.69](./CHANGELOG.md#v9169)** · 캔버스 연동, MiniMax H3, 중단된 영상 생성 재개를 지원합니다.

[자세한 변경 사항](./CHANGELOG.md) · [전체 기록(중국어 간체)](../../README.md#更新日志)
