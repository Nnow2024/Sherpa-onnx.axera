# Sherpa-onnx.axera

Sherpa-ONNX 是一个基于 ONNX Runtime 的轻量级语音识别和处理工具箱，专注于在本地设备上实现高性能、低延迟的流式与离线语音识别。该项目已完整支持 AX650N 作为推理后端，并可充分利用 NPU 加速能力。得益于此框架的深度适配，目前在 AX650 平台上已经能够完美运行多款业界顶尖的开源大模型——包括用于高精度语音识别（ASR）的 SenseVoice、FireRedASR-ctc ，以及用于轻量级高自然度语音合成（TTS）的 Kokoro 模型。

## 一、SenseVoice的使用

### 1. 获取模型文件

**方式一：手动下载**

访问 [SenseVoice 模型仓库](https://huggingface.co/M5Stack/SenseVoiceSmall-axmodel) 进行下载，随后上传到 AI Pyramid 设备。

**方式二：命令行克隆**

如果没有安装git-lfs，则需要
```bash
apt install git-lfs
```
安装完成后，执行以下命令初始化
```bash
git lfs install
```
接下来克隆模型文件：
```bash
git clone https://huggingface.co/M5Stack/SenseVoiceSmall-axmodel
```
如遇到网络问题，可换为国内镜像链接：
```bash
git clone https://hf-mirror.com/M5Stack/SenseVoiceSmall-axmodel
```
如果以上clone失败，可换为huggingface-cli进行下载：
```bash
pip install -U huggingface_hub

export HF_ENDPOINT=https://hf-mirror.com

hf download M5Stack/SenseVoiceSmall-axmodel --local-dir /root/SenseVoiceSmall-axmodel
```

### 1.1 模型文件说明

克隆完成后，目录结构如下：
```text
root@ax650:~/SenseVoiceSmall-axmodel# ls -lh
total 328K
-rw-r--r-- 1 root root   24 Apr 21 15:31 README.md
drwxr-xr-x 2 root root 4.0K Apr 21 15:34 ax630c
drwxr-xr-x 2 root root 4.0K Apr 21 15:51 ax650
drwxr-xr-x 2 root root 4.0K Apr 21 15:31 test_wavs
-rw-r--r-- 1 root root 309K Apr 21 15:31 tokens.txt
root@ax650:~/SenseVoiceSmall-axmodel#
```

### 2. 下载预编译程序

下载 [Sherpa-ONNX](https://github.com/k2-fsa/sherpa-onnx) 的预编译二进制文件：

**方式一：手动下载**

访问 [Sherpa-ONNX Release](https://github.com/k2-fsa/sherpa-onnx/releases/download/v1.12.20/sherpa-onnx-v1.12.20-axera-ax650-linux-aarch64-shared.tar.bz2) 页面 下载。

**方式二：命令行下载**
```bash
cd SenseVoiceSmall-axmodel
wget https://github.com/k2-fsa/sherpa-onnx/releases/download/v1.12.20/sherpa-onnx-v1.12.20-axera-ax650-linux-aarch64-shared.tar.bz2
```

### 2.1 解压文件

```bash
tar xvf sherpa-onnx-v1.12.20-axera-ax650-linux-aarch64-shared.tar.bz2
rm sherpa-onnx-v1.12.20-axera-ax650-linux-aarch64-shared.tar.bz2
```

### 2.2 可执行程序说明

解压后的 bin 目录包含多个预编译程序，主要文件如下：
```text
root@ax650:~/SenseVoiceSmall-axmodel# ls -lh sherpa-onnx-v1.12.20-axera-ax650-linux-aarch64-shared/bin/
total 42M
-rwxr-xr-x 1 1001 1001 1.8M Dec 17 21:10 sherpa-onnx
-rwxr-xr-x 1 1001 1001 1.8M Dec 17 21:10 sherpa-onnx-alsa
-rwxr-xr-x 1 1001 1001 1.7M Dec 17 21:10 sherpa-onnx-alsa-offline
-rwxr-xr-x 1 1001 1001 324K Dec 17 21:10 sherpa-onnx-alsa-offline-audio-tagging
-rwxr-xr-x 1 1001 1001 324K Dec 17 21:10 sherpa-onnx-alsa-offline-speaker-identification
-rwxr-xr-x 1 1001 1001 582K Dec 17 21:10 sherpa-onnx-keyword-spotter
-rwxr-xr-x 1 1001 1001 582K Dec 17 21:10 sherpa-onnx-keyword-spotter-alsa
-rwxr-xr-x 1 1001 1001 711K Dec 17 21:10 sherpa-onnx-keyword-spotter-microphone
-rwxr-xr-x 1 1001 1001 1.9M Dec 17 21:10 sherpa-onnx-microphone
-rwxr-xr-x 1 1001 1001 1.9M Dec 17 21:10 sherpa-onnx-microphone-offline
-rwxr-xr-x 1 1001 1001 453K Dec 17 21:10 sherpa-onnx-microphone-offline-audio-tagging
-rwxr-xr-x 1 1001 1001 517K Dec 17 21:10 sherpa-onnx-microphone-offline-speaker-identification
-rwxr-xr-x 1 1001 1001 1.7M Dec 17 21:10 sherpa-onnx-offline
```

### 3. 语音识别示例

#### 3.1 离线文件识别

执行以下命令对单个音频文件进行识别：
```bash
./sherpa-onnx-v1.12.20-axera-ax650-linux-aarch64-shared/bin/sherpa-onnx-offline --sense-voice-model=ax650/model-10-seconds.axmodel --tokens=tokens.txt --provider=axera test_wavs/en.wav
```

输出结果：
```text
/k2-fsa/sherpa-onnx/sherpa-onnx/csrc/parse-options.cc:Read:373 ./sherpa-onnx-v1.12.20-axera-ax650-linux-aarch64-shared/bin/sherpa-onnx-offline --sense-voice-model=ax650/model-10-seconds.axmodel --tokens=tokens.txt --provider=axera test_wavs/en.wav

OfflineRecognizerConfig(feat_config=FeatureExtractorConfig(sampling_rate=16000, feature_dim=80, low_freq=20, high_freq=-400, dither=0, normalize_samples=True, snip_edges=False), model_config=OfflineModelConfig(transducer=OfflineTransducerModelConfig(encoder_filename="", decoder_filename="", joiner_filename=""), paraformer=OfflineParaformerModelConfig(model=""), nemo_ctc=OfflineNemoEncDecCtcModelConfig(model=""), whisper=OfflineWhisperModelConfig(encoder="", decoder="", language="", task="transcribe", tail_paddings=-1), fire_red_asr=OfflineFireRedAsrModelConfig(encoder="", decoder=""), tdnn=OfflineTdnnModelConfig(model=""), zipformer_ctc=OfflineZipformerCtcModelConfig(model=""), wenet_ctc=OfflineWenetCtcModelConfig(model=""), sense_voice=OfflineSenseVoiceModelConfig(model="ax650/model-10-seconds.axmodel", language="auto", use_itn=False), moonshine=OfflineMoonshineModelConfig(preprocessor="", encoder="", uncached_decoder="", cached_decoder=""), dolphin=OfflineDolphinModelConfig(model=""), canary=OfflineCanaryModelConfig(encoder="", decoder="", src_lang="", tgt_lang="", use_pnc=True), omnilingual=OfflineOmnilingualAsrCtcModelConfig(model=""), telespeech_ctc="", tokens="tokens.txt", num_threads=2, debug=False, provider="axera", model_type="", modeling_unit="cjkchar", bpe_vocab=""), lm_config=OfflineLMConfig(model="", scale=0.5, lodr_scale=0.01, lodr_fst="", lodr_backoff_id=-1), ctc_fst_decoder_config=OfflineCtcFstDecoderConfig(graph="", max_active=3000), decoding_method="greedy_search", max_active_paths=4, hotwords_file="", hotwords_score=1.5, blank_penalty=0, rule_fsts="", rule_fars="", hr=HomophoneReplacerConfig(lexicon="", rule_fsts=""))
Creating recognizer ...
recognizer created in 0.379 s
Started
Done!

test_wavs/en.wav
{"lang": "<|en|>", "emotion": "<|EMO_UNKNOWN|>", "event": "<|Speech|>", "text": "the tribal chieftain called for the boy and presented him with fifty pieces of gold", "timestamps": [0.90, 1.26, 1.56, 1.80, 2.16, 2.46, 2.76, 2.94, 3.12, 3.60, 3.96, 4.50, 4.74, 5.10, 5.52, 5.88, 6.24], "durations": [], "tokens":["the", " tri", "bal", " chief", "tain", " called", " for", " the", " boy", " and", " presented", " him", " with", " fifty", " pieces", " of", " gold"], "ys_log_probs": [], "words": []}
----
num threads: 2
decoding method: greedy_search
Elapsed seconds: 0.103 s
Real time factor (RTF): 0.103 / 7.152 = 0.014
```

#### 3.2 带 VAD 的长音频分段识别

对较长的音频文件进行分段识别需要先获取 VAD（语音活动检测）模型。

**获取 VAD 模型**
```bash
wget https://github.com/k2-fsa/sherpa-onnx/releases/download/asr-models/silero_vad.onnx
```

**获取测试音频（或使用本地音频文件）**
```bash
wget https://github.com/k2-fsa/sherpa-onnx/releases/download/asr-models/Obama.wav
```

**执行长音频识别**
```bash
./sherpa-onnx-v1.12.20-axera-ax650-linux-aarch64-shared/bin/sherpa-onnx-vad-with-offline-asr --silero-vad-model=silero_vad.onnx --sense-voice-model=ax650/model-10-seconds.axmodel --tokens=tokens.txt --provider=axera Obama.wav
```

输出结果：
```text
/k2-fsa/sherpa-onnx/sherpa-onnx/csrc/parse-options.cc:Read:373 ./sherpa-onnx-v1.12.20-axera-ax650-linux-aarch64-shared/bin/sherpa-onnx-vad-with-offline-asr --silero-vad-model=silero_vad.onnx --sense-voice-model=ax650/model-10-seconds.axmodel --tokens=tokens.txt --provider=axera Obama.wav

VadModelConfig(silero_vad=SileroVadModelConfig(model="silero_vad.onnx", threshold=0.5, min_silence_duration=0.5, min_speech_duration=0.25, max_speech_duration=20, window_size=512, neg_threshold=-1), ten_vad=TenVadModelConfig(model="", threshold=0.5, min_silence_duration=0.5, min_speech_duration=0.25, max_speech_duration=20, window_size=256), sample_rate=16000, num_threads=1, provider="cpu", debug=False)
OfflineRecognizerConfig(feat_config=FeatureExtractorConfig(sampling_rate=16000, feature_dim=80, low_freq=20, high_freq=-400, dither=0, normalize_samples=True, snip_edges=False), model_config=OfflineModelConfig(transducer=OfflineTransducerModelConfig(encoder_filename="", decoder_filename="", joiner_filename=""), paraformer=OfflineParaformerModelConfig(model=""), nemo_ctc=OfflineNemoEncDecCtcModelConfig(model=""), whisper=OfflineWhisperModelConfig(encoder="", decoder="", language="", task="transcribe", tail_paddings=-1), fire_red_asr=OfflineFireRedAsrModelConfig(encoder="", decoder=""), tdnn=OfflineTdnnModelConfig(model=""), zipformer_ctc=OfflineZipformerCtcModelConfig(model=""), wenet_ctc=OfflineWenetCtcModelConfig(model=""), sense_voice=OfflineSenseVoiceModelConfig(model="ax650/model-10-seconds.axmodel", language="auto", use_itn=False), moonshine=OfflineMoonshineModelConfig(preprocessor="", encoder="", uncached_decoder="", cached_decoder=""), dolphin=OfflineDolphinModelConfig(model=""), canary=OfflineCanaryModelConfig(encoder="", decoder="", src_lang="", tgt_lang="", use_pnc=True), omnilingual=OfflineOmnilingualAsrCtcModelConfig(model=""), telespeech_ctc="", tokens="tokens.txt", num_threads=2, debug=False, provider="axera", model_type="", modeling_unit="cjkchar", bpe_vocab=""), lm_config=OfflineLMConfig(model="", scale=0.5, lodr_scale=0.01, lodr_fst="", lodr_backoff_id=-1), ctc_fst_decoder_config=OfflineCtcFstDecoderConfig(graph="", max_active=3000), decoding_method="greedy_search", max_active_paths=4, hotwords_file="", hotwords_score=1.5, blank_penalty=0, rule_fsts="", rule_fars="", hr=HomophoneReplacerConfig(lexicon="", rule_fsts=""))
Creating recognizer ...
Recognizer created!
Started
Reading: Obama.wav
Started!
9.286 -- 12.428: everybody all right everybody go ahead and have a seat
13.094 -- 14.988: how's everybody doing today
18.694 -- 20.748: how about tim spicer
25.894 -- 31.948: i am here with students at wakefield high school in arlington virginia
/k2-fsa/sherpa-onnx/sherpa-onnx/csrc/axera/offline-sense-voice-model-axera.cc:ApplyLFR:145 Number of input frames 259 is too large. Truncate it to 167 frames.
/k2-fsa/sherpa-onnx/sherpa-onnx/csrc/axera/offline-sense-voice-model-axera.cc:ApplyLFR:148 Recognition result may be truncated/incomplete. Please select a model accepting longer audios.
32.710 -- 48.332: and we've got students tuning in from all across america from kindergarten through twelfth grade and i am just so glad that
/k2-fsa/sherpa-onnx/sherpa-onnx/csrc/axera/offline-sense-voice-model-axera.cc:ApplyLFR:145 Number of input frames 256 is too large. Truncate it to 167 frames.
/k2-fsa/sherpa-onnx/sherpa-onnx/csrc/axera/offline-sense-voice-model-axera.cc:ApplyLFR:148 Recognition result may be truncated/incomplete. Please select a model accepting longer audios.
54.406 -- 69.804: now i know that for many of you today is the first day of school and for those of you in kindergarten or starting middle or high school it's your
70.630 -- 76.012: i imagine there's some seniors out there who are feeling pretty good right now with just one more year to go
78.790 -- 87.148: and no matter what grade you're in some of you are probably wishing it we still summer and you could have stayed in bed just a little bit longer this morning
87.942 -- 89.420: i know that field
/k2-fsa/sherpa-onnx/sherpa-onnx/csrc/axera/offline-sense-voice-model-axera.cc:ApplyLFR:145 Number of input frames 333 is too large. Truncate it to 167 frames.
/k2-fsa/sherpa-onnx/sherpa-onnx/csrc/axera/offline-sense-voice-model-axera.cc:ApplyLFR:148 Recognition result may be truncated/incomplete. Please select a model accepting longer audios.
91.654 -- 111.708: when i was young my family lived overseas i lived in indonesia for a few years and my mother she didn't have the money to send me were all the american kids
112.230 -- 118.796: monday through friday but because she had to go to work the only time she could do it was at 430 in the morning
120.038 -- 127.308: now as you might imagine i wasn't too happy about getting up that early and a lot of times i'd fall asleep right there at the kitchen table
128.262 -- 135.020: but whenever i'd complained my mother would just give me one of those looks and she'd say this is no picnic for me either busster
/k2-fsa/sherpa-onnx/sherpa-onnx/csrc/axera/offline-sense-voice-model-axera.cc:ApplyLFR:145 Number of input frames 278 is too large. Truncate it to 167 frames.
/k2-fsa/sherpa-onnx/sherpa-onnx/csrc/axera/offline-sense-voice-model-axera.cc:ApplyLFR:148 Recognition result may be truncated/incomplete. Please select a model accepting longer audios.
137.094 -- 153.804: so i know that some of you are still adjusting to being back at school but i'm here today because i have something important to discuss with you i'm here because i want to talk
/k2-fsa/sherpa-onnx/sherpa-onnx/csrc/axera/offline-sense-voice-model-axera.cc:ApplyLFR:145 Number of input frames 372 is too large. Truncate it to 167 frames.
/k2-fsa/sherpa-onnx/sherpa-onnx/csrc/axera/offline-sense-voice-model-axera.cc:ApplyLFR:148 Recognition result may be truncated/incomplete. Please select a model accepting longer audios.
154.470 -- 176.828: i've given a lot of speeches about education and i've talked about responsibility a lot i've talked about teachers responsibility
176.902 -- 180.780: with the xbox i've talked a lot about
/k2-fsa/sherpa-onnx/sherpa-onnx/csrc/axera/offline-sense-voice-model-axera.cc:ApplyLFR:145 Number of input frames 198 is too large. Truncate it to 167 frames.
/k2-fsa/sherpa-onnx/sherpa-onnx/csrc/axera/offline-sense-voice-model-axera.cc:ApplyLFR:148 Recognition result may be truncated/incomplete. Please select a model accepting longer audios.
181.350 -- 193.292: your government's responsibility for setting high standards and supporting teachers and principals and turning around schools that aren't working where students aren't getting the
193.990 -- 195.372: but at the end of the day
196.006 -- 206.060: we can have the most dedicated teachers the most supportive parents the best schools in the world and none of it will make a difference none of it will matter
206.694 -- 210.700: unless all of you fulfill your responsibilities
/k2-fsa/sherpa-onnx/sherpa-onnx/csrc/axera/offline-sense-voice-model-axera.cc:ApplyLFR:145 Number of input frames 209 is too large. Truncate it to 167 frames.
/k2-fsa/sherpa-onnx/sherpa-onnx/csrc/axera/offline-sense-voice-model-axera.cc:ApplyLFR:148 Recognition result may be truncated/incomplete. Please select a model accepting longer audios.
211.238 -- 223.820: unless you show up to those schools unless you pay attention to those teachers unless you listen to your parents and grandparents and other adults and put in the hard work
224.646 -- 226.604: that's what i want to focus on today
227.110 -- 230.924: the responsibility each of you has for your education
231.718 -- 234.860: i want to start with the responsibility you have to yourself
235.654 -- 239.084: every single one of you has something that you're good at
239.782 -- 242.412: every single one of you has something to offer
242.982 -- 247.596: and you have a responsibility to yourself to discover what that is
248.326 -- 251.500: that's the opportunity an education can provide
/k2-fsa/sherpa-onnx/sherpa-onnx/csrc/axera/offline-sense-voice-model-axera.cc:ApplyLFR:145 Number of input frames 170 is too large. Truncate it to 167 frames.
/k2-fsa/sherpa-onnx/sherpa-onnx/csrc/axera/offline-sense-voice-model-axera.cc:ApplyLFR:148 Recognition result may be truncated/incomplete. Please select a model accepting longer audios.
252.326 -- 262.604: maybe you could be a great writer maybe even good enough to write a book or articles in a newspaper but you might not know it until you write that english paper
263.078 -- 265.900: that english class paper that's assigned to you
/k2-fsa/sherpa-onnx/sherpa-onnx/csrc/axera/offline-sense-voice-model-axera.cc:ApplyLFR:145 Number of input frames 200 is too large. Truncate it to 167 frames.
/k2-fsa/sherpa-onnx/sherpa-onnx/csrc/axera/offline-sense-voice-model-axera.cc:ApplyLFR:148 Recognition result may be truncated/incomplete. Please select a model accepting longer audios.
266.694 -- 278.732: maybe you could be an innovator or an inventor maybe even good enough to come up with the next iphone or the new medicine or vaccine but you might not know it until you do your problem
279.814 -- 284.844: maybe you could be a mayor or a senator or a supreme court justice
285.350 -- 290.188: but you might not know that until you join student government or the debate team
291.558 -- 296.780: and no matter what you want to do with your life i guarantee that you'll need an education to do it
/k2-fsa/sherpa-onnx/sherpa-onnx/csrc/axera/offline-sense-voice-model-axera.cc:ApplyLFR:145 Number of input frames 282 is too large. Truncate it to 167 frames.
/k2-fsa/sherpa-onnx/sherpa-onnx/csrc/axera/offline-sense-voice-model-axera.cc:ApplyLFR:148 Recognition result may be truncated/incomplete. Please select a model accepting longer audios.
297.318 -- 314.284: you want to be a doctor or a teacher or a police officer you want to be a nurse or an architect a lawyer or a member of our military you're going to need a good education
315.174 -- 319.852: you've got to train for it and work for it and learn for it
320.518 -- 323.660: and this isn't just important for your own life and your own future
324.678 -- 333.004: what you make of your education will decide nothing less than the future of this country the future of america depends on you
num threads: 2
decoding method: greedy_search
Elapsed seconds: 20.909 s
Real time factor (RTF): 20.909 / 334.234 = 0.063
```

#### 3.3 麦克风实时识别

AX650 DEMO 可以通过TYPE-C 耳机。

执行以下命令查看系统中可用的音频设备：
```bash
arecord -l
```

输出示例：
```text
**** List of CAPTURE Hardware Devices ****
card 0: Loopback [Loopback], device 0: Loopback PCM [Loopback PCM]
  Subdevices: 8/8
  Subdevice #0: subdevice #0
  Subdevice #1: subdevice #1
  Subdevice #2: subdevice #2
  Subdevice #3: subdevice #3
  Subdevice #4: subdevice #4
  Subdevice #5: subdevice #5
  Subdevice #6: subdevice #6
  Subdevice #7: subdevice #7
card 0: Loopback [Loopback], device 1: Loopback PCM [Loopback PCM]
  Subdevices: 8/8
  Subdevice #0: subdevice #0
  Subdevice #1: subdevice #1
  Subdevice #2: subdevice #2
  Subdevice #3: subdevice #3
  Subdevice #4: subdevice #4
  Subdevice #5: subdevice #5
  Subdevice #6: subdevice #6
  Subdevice #7: subdevice #7
card 1: Audio [Axera Audio], device 0: 10070000.i2s_mst-i2s-hifi i2s-hifi-0 []
  Subdevices: 1/1
  Subdevice #0: subdevice #0
card 1: Audio [Axera Audio], device 1: 10071000.i2s_mst-i2s-hifi i2s-hifi-1 []
  Subdevices: 1/1
  Subdevice #0: subdevice #0
card 1: Audio [Axera Audio], device 2: 2033000.i2s_mst-ES7243l HiFi 0 es7243l.0-0016-2 [2033000.i2s_mst-ES7243l HiFi 0 es7243l.0-0016-2]
  Subdevices: 1/1
  Subdevice #0: subdevice #0
card 2: DSP [Chu2 DSP], device 0: USB Audio [USB Audio]
  Subdevices: 1/1
  Subdevice #0: subdevice #0
```

执行以下命令开启麦克风实时识别（请根据实际情况修改麦克风设备名）：
```bash
./sherpa-onnx-v1.12.20-axera-ax650-linux-aarch64-shared/bin/sherpa-onnx-vad-alsa-offline-asr --silero-vad-model=silero_vad.onnx --sense-voice-model=ax650/model-10-seconds.axmodel --tokens=tokens.txt --provider=axera plughw:2,0
```

输出示例：
```text
/k2-fsa/sherpa-onnx/sherpa-onnx/csrc/parse-options.cc:Read:373 ./sherpa-onnx-v1.12.20-axera-ax650-linux-aarch64-shared/bin/sherpa-onnx-vad-alsa-offline-asr --silero-vad-model=silero_vad.onnx --sense-voice-model=ax650/model-10-seconds.axmodel --tokens=tokens.txt --provider=axera plughw:2,0

VadModelConfig(silero_vad=SileroVadModelConfig(model="silero_vad.onnx", threshold=0.5, min_silence_duration=0.5, min_speech_duration=0.25, max_speech_duration=20, window_size=512, neg_threshold=-1), ten_vad=TenVadModelConfig(model="", threshold=0.5, min_silence_duration=0.5, min_speech_duration=0.25, max_speech_duration=20, window_size=256), sample_rate=16000, num_threads=1, provider="cpu", debug=False)
OfflineRecognizerConfig(feat_config=FeatureExtractorConfig(sampling_rate=16000, feature_dim=80, low_freq=20, high_freq=-400, dither=0, normalize_samples=True, snip_edges=False), model_config=OfflineModelConfig(transducer=OfflineTransducerModelConfig(encoder_filename="", decoder_filename="", joiner_filename=""), paraformer=OfflineParaformerModelConfig(model=""), nemo_ctc=OfflineNemoEncDecCtcModelConfig(model=""), whisper=OfflineWhisperModelConfig(encoder="", decoder="", language="", task="transcribe", tail_paddings=-1), fire_red_asr=OfflineFireRedAsrModelConfig(encoder="", decoder=""), tdnn=OfflineTdnnModelConfig(model=""), zipformer_ctc=OfflineZipformerCtcModelConfig(model=""), wenet_ctc=OfflineWenetCtcModelConfig(model=""), sense_voice=OfflineSenseVoiceModelConfig(model="ax650/model-10-seconds.axmodel", language="auto", use_itn=False), moonshine=OfflineMoonshineModelConfig(preprocessor="", encoder="", uncached_decoder="", cached_decoder=""), dolphin=OfflineDolphinModelConfig(model=""), canary=OfflineCanaryModelConfig(encoder="", decoder="", src_lang="", tgt_lang="", use_pnc=True), omnilingual=OfflineOmnilingualAsrCtcModelConfig(model=""), telespeech_ctc="", tokens="tokens.txt", num_threads=2, debug=False, provider="axera", model_type="", modeling_unit="cjkchar", bpe_vocab=""), lm_config=OfflineLMConfig(model="", scale=0.5, lodr_scale=0.01, lodr_fst="", lodr_backoff_id=-1), ctc_fst_decoder_config=OfflineCtcFstDecoderConfig(graph="", max_active=3000), decoding_method="greedy_search", max_active_paths=4, hotwords_file="", hotwords_score=1.5, blank_penalty=0, rule_fsts="", rule_fars="", hr=HomophoneReplacerConfig(lexicon="", rule_fsts=""))
Creating recognizer ...
Recognizer created!
Current sample rate: 16000
Recording started!
Use recording device: plughw:2,0
Started. Please speak
 0: hello hello hello
 1: hello
^C
Caught Ctrl + C. Exiting...
```

## 二、FireRedASR 使用

### 1. 获取模型

同样的，先下载模型
```bash
export HF_ENDPOINT=https://hf-mirror.com

hf download Abandon-ht/FireRedASR2.axera --local-dir /root/FireRedASR2.axera
```
进入目录后，解压文件
```bash
tar xvf build-axera-linux-aarch64-ax650.tar.gz
```

### 2. 运行识别

运行命令：
```bash
./install/bin/sherpa-onnx-vad-with-offline-asr  --provider=axera --num-threads=8   --silero-vad-model=./silero_vad.onnx   --fire-red-asr-ctc=./model.npu.axmodel   --tokens=./tokens.txt   ./lei-jun-test.wav
```

运行结果如下：
```text
/home/m5stack/Workspace/kaldi/sherpa-onnx/sherpa-onnx/csrc/parse-options.cc:Read:373 ./install/bin/sherpa-onnx-vad-with-offline-asr --provider=axera --num-threads=8 --silero-vad-model=./silero_vad.onnx --fire-red-asr-ctc=./model.npu.axmodel --tokens=./tokens.txt ./lei-jun-test.wav

VadModelConfig(silero_vad=SileroVadModelConfig(model="./silero_vad.onnx", threshold=0.5, min_silence_duration=0.5, min_speech_duration=0.25, max_speech_duration=20, window_size=512, neg_threshold=-1), ten_vad=TenVadModelConfig(model="", threshold=0.5, min_silence_duration=0.5, min_speech_duration=0.25, max_speech_duration=20, window_size=256), sample_rate=16000, num_threads=1, provider="cpu", debug=False)
OfflineRecognizerConfig(feat_config=FeatureExtractorConfig(sampling_rate=16000, feature_dim=80, low_freq=20, high_freq=-400, dither=0, normalize_samples=True, snip_edges=False), model_config=OfflineModelConfig(transducer=OfflineTransducerModelConfig(encoder_filename="", decoder_filename="", joiner_filename=""), paraformer=OfflineParaformerModelConfig(model=""), nemo_ctc=OfflineNemoEncDecCtcModelConfig(model=""), whisper=OfflineWhisperModelConfig(encoder="", decoder="", language="", task="transcribe", tail_paddings=-1, enable_token_timestamps=False, enable_segment_timestamps=False), fire_red_asr=OfflineFireRedAsrModelConfig(encoder="", decoder=""), tdnn=OfflineTdnnModelConfig(model=""), zipformer_ctc=OfflineZipformerCtcModelConfig(model=""), wenet_ctc=OfflineWenetCtcModelConfig(model=""), sense_voice=OfflineSenseVoiceModelConfig(model="", language="auto", use_itn=False), moonshine=OfflineMoonshineModelConfig(preprocessor="", encoder="", uncached_decoder="", cached_decoder="", merged_decoder=""), dolphin=OfflineDolphinModelConfig(model=""), canary=OfflineCanaryModelConfig(encoder="", decoder="", src_lang="", tgt_lang="", use_pnc=True), omnilingual=OfflineOmnilingualAsrCtcModelConfig(model=""), funasr_nano=OfflineFunASRNanoModelConfig(encoder_adaptor="", llm="", embedding="", tokenizer="", system_prompt="You are a helpful assistant.", user_prompt="语音转写：", max_new_tokens=512, temperature=1e-06, top_p=0.8, seed=42, language="", itn=True, hotwords=""), medasr=OfflineMedAsrCtcModelConfig(model=""), fire_red_asr_ctc=OfflineFireRedAsrCtcModelConfig(model="./model.npu.axmodel"), telespeech_ctc="", tokens="./tokens.txt", num_threads=8, debug=False, provider="axera", model_type="", modeling_unit="cjkchar", bpe_vocab=""), lm_config=OfflineLMConfig(model="", scale=0.5, lodr_scale=0.01, lodr_fst="", lodr_backoff_id=-1), ctc_fst_decoder_config=OfflineCtcFstDecoderConfig(graph="", max_active=3000), decoding_method="greedy_search", max_active_paths=4, hotwords_file="", hotwords_score=1.5, blank_penalty=0, rule_fsts="", rule_fars="", hr=HomophoneReplacerConfig(lexicon="", rule_fsts=""))
Creating recognizer ...
Recognizer created!
Started
Reading: ./lei-jun-test.wav
Started!
28.934 -- 36.012: 朋友们晚上好欢迎大家来参加今天晚上的活动谢谢大家
42.118 -- 46.380: 这是我第四次颁年度演讲
46.918 -- 57.580: 前三次呢因为疫情的原因都在小米科技园内举办现场呢人很少这是第四
58.182 -- 66.860: 我们仔细想了想我们还子想办一个比较大的聚会然后呢让我们的新朋友老朋友一起聚一聚
67.718 -- 70.892: 今天的话呢我们就在北京的
71.654 -- 85.804: 国家会议中心呢举办了这么一个活动现场呢来了很多人大概有三千五百人还有很多很多的朋友
86.342 -- 90.892: 再一次呢对大家的参加表示感谢谢谢大家
98.470 -- 104.492: 两个月前我参加了今年武汉大学的毕业典礼
105.926 -- 107.340: 今年呢是
107.910 -- 110.700: 武汉大学建校一百三十周年
111.750 -- 112.844: 作为校友
113.350 -- 117.228: 被母校邀请在毕业典礼上致
118.054 -- 122.604: 这对我来说是至高无上的荣誉
123.654 -- 125.676: 站在讲台的那一刻
126.246 -- 128.620: 面对全校师生
129.190 -- 134.188: 关于武大的所有的记忆一下子涌现在脑海里
134.982 -- 137.676: 今天呢我就先和大家聊聊
138.278 -- 139.500: 大往事
141.830 -- 143.820: 那还是三十六年前
145.926 -- 147.660: 一九八七年
148.678 -- 151.628: 我呢考上了武汉大学的计算机系
152.678 -- 156.716: 在武汉大学的图书馆里看了一本书
157.574 -- 158.636: 硅谷之火
159.334 -- 161.644: 建立了我一生的梦想
163.302 -- 164.460: 看完书以后
165.286 -- 166.444: 热血沸腾
167.590 -- 169.324: 激动的睡不着觉
170.406 -- 171.244: 我还记得
172.006 -- 174.668: 那天晚上星光很亮
175.398 -- 177.676: 我就在五武大的操场上
178.342 -- 179.788: 就是屏幕上这个操场
180.774 -- 182.476: 走了一圈又一圈
182.950 -- 185.228: 走了整整一个晚上
186.470 -- 187.756: 我心里有堂团火
188.934 -- 191.820: 我也想办一个伟大的公司
193.958 -- 194.828: 就是这样
197.606 -- 202.508: 梦想之火在我心里彻底点燃了
209.766 -- 212.556: 但是一个大一的新
220.326 -- 222.732: 但是一个大一的新
223.814 -- 227.052: 一个从县城里出来的年轻人
228.134 -- 230.636: 什么也不会什么也没有
231.526 -- 236.332: 就想创办一家伟大的公司这不就是天荒夜谭吗
237.574 -- 242.284: 这么离谱的一个梦想该如何实现呢
243.846 -- 246.924: 那天晚上我想了一整晚上
247.974 -- 248.972: 说实话
250.342 -- 253.804: 越想越糊涂完全理不清头绪
254.982 -- 259.884: 后来我在想哎干脆别想了把书念好后
260.422 -- 261.388: 是正事
262.150 -- 265.676: 所以呢我就下定决心认认正真读书
266.662 -- 267.180: 那么
268.486 -- 271.404: 我怎么能够把书读的不同反响呢
num threads: 8
decoding method: greedy_search
Elapsed seconds: 22.233 s
Real time factor (RTF): 22.233 / 272.398 = 0.082
```

## 三、Kokoro TTS使用

### 1. 获取模型文件

目前AX650支持kokoro-multi-lang-v1_0和kokoro-multi-lang-v1_1。

详细文档链接参考：https://k2-fsa.github.io/sherpa/onnx/tts/all/Chinese-English/kokoro-multi-lang-v1_0.html 和 https://k2-fsa.github.io/sherpa/onnx/tts/all/Chinese-English/kokoro-multi-lang-v1_1.html 。

主要区别点在于v1_0 有 53 个说话人，v1_1 有 103 个说话人。v1_1 偏中文音色池，v1_0 保留了美式/英式/西语/法语/印地语/意大利语/日语/葡萄牙语/中文音色。

kokoro-multi-lang-v1_0 下载地址：
https://huggingface.co/M5Stack/kokoro-multi-lang-v1_0-axmodel

kokoro-multi-lang-v1_1 下载地址：
https://huggingface.co/M5Stack/kokoro-multi-lang-v1_1-axmodel

### 2. 下载可执行文件

```bash
wget https://github.com/Abandon-ht/sherpa-onnx/releases/download/axera/build.tar.gz
```

下载完成后解压。

查看目录：
```text
root@ax650:~/kokora-ax650# ls -lh
total 59M
drwxrwxr-x 6 axera axera 4.0K Apr 24 11:07 build
-rw-r--r-- 1 root  root   59M Apr 24 15:34 build.tar.gz
drwxr-xr-x 4 axera axera 4.0K Apr 24 11:07 kokoro-multi-lang-v1_0
drwxr-xr-x 8 root  root  4.0K Apr 24 16:44 kokoro-multi-lang-v1_1-axmodel
```

### 3. 生成TTS

kokoro-multi-lang-v1_0和kokoro-multi-lang-v1_1 使用模型不一样，所以命令有所区别，可以参考以下命令进行修改。

**kokoro-multi-lang-v1_0命令：**

```bash
build/bin/sherpa-onnx-offline-tts \
    --num-threads=8 \
    --provider=axera \
    --kokoro-model=./kokoro-multi-lang-v1_0/encoder_token_128.axmodel,./kokoro-multi-lang-v1_0/duration_predictor.onnx,./kokoro-multi-lang-v1_0/text_encoder_token_128_frame_198.axmodel,./kokoro-multi-lang-v1_0/f0n_shared_frame_198.axmodel,./kokoro-multi-lang-v1_0/f0n_head_frame_198.axmodel,./kokoro-multi-lang-v1_0/decoder_front_198.axmodel,./kokoro-multi-lang-v1_0/vocoder_core_396.axmodel,./kokoro-multi-lang-v1_0/vocoder_tail.onnx \
    --kokoro-voices=./kokoro-multi-lang-v1_0/voices.bin \
    --kokoro-tokens=./kokoro-multi-lang-v1_0/tokens.txt \
    --kokoro-data-dir=./kokoro-multi-lang-v1_0/espeak-ng-data \
    --kokoro-lexicon=./kokoro-multi-lang-v1_0/lexicon-us-en.txt,./kokoro-multi-lang-v1_0/lexicon-zh.txt \
    --tts-rule-fsts=./kokoro-multi-lang-v1_0/date-zh.fst,./kokoro-multi-lang-v1_0/number-zh.fst \
    --sid=1 \
    --output-filename="./kokoro-1.0-sid-1-en.wav" \
    "你好吗？Friends fell out often because life was changing so fast. The easiest thing in the world was to lose touch with someone."
```

输出为：
```text
sample=23745, progress=0.333333
sample=90039, progress=0.666667
sample=87278, progress=1.000000
Number of threads: 8
Elapsed seconds: 1.700 s
Audio duration: 8.378 s
Real-time factor (RTF): 1.700/8.378 = 0.203
The text is: 你好吗？Friends fell out often because life was changing so fast. The easiest thing in the world was to lose touch with someone.. Speaker ID: 1
Saved to ./kokoro-1.0-sid-1-en.wav successfully!
```

**kokoro-multi-lang-v1_1命令：**

```bash
build/bin/sherpa-onnx-offline-tts \
    --provider=axera \
    --num-threads=8 \
    --kokoro-model=./kokoro-multi-lang-v1_1-axmodel/ax650/encoder_token_256.axmodel,./kokoro-multi-lang-v1_1-axmodel/onnx/duration_predictor.onnx,./kokoro-multi-lang-v1_1-axmodel/ax650/text_encoder_token_256_frame_396.axmodel,./kokoro-multi-lang-v1_1-axmodel/ax650/f0n_shared_frame_396.axmodel,./kokoro-multi-lang-v1_1-axmodel/ax650/f0n_head_frame_396.axmodel,./kokoro-multi-lang-v1_1-axmodel/ax650/decoder_front_396.axmodel,./kokoro-multi-lang-v1_1-axmodel/ax650/vocoder_core.axmodel,./kokoro-multi-lang-v1_1-axmodel/onnx/vocoder_tail.onnx \
    --kokoro-voices=./kokoro-multi-lang-v1_1-axmodel/voices.bin \
    --kokoro-tokens=./kokoro-multi-lang-v1_1-axmodel/tokens.txt \
    --kokoro-data-dir=./kokoro-multi-lang-v1_1-axmodel/espeak-ng-data \
    --kokoro-lexicon=./kokoro-multi-lang-v1_1-axmodel/lexicon-us-en.txt,./kokoro-multi-lang-v1_1-axmodel/lexicon-zh.txt \
    --tts-rule-fsts=./kokoro-multi-lang-v1_1-axmodel/date-zh.fst,./kokoro-multi-lang-v1_1-axmodel/number-zh.fst \
    --sid=1 \
    --speed=1.2 \
    --output-filename=./kokoro-v1_1-ax650-sid-1.wav \
    "你好吗？Friends fell out often because life was changing so fast. The easiest thing in the world was to lose touch with someone."
```

如果更换音色，可参考 https://k2-fsa.github.io/sherpa/onnx/tts/all/Chinese-English/kokoro-multi-lang-v1_0.html 和 https://k2-fsa.github.io/sherpa/onnx/tts/all/Chinese-English/kokoro-multi-lang-v1_1.html 中的音色id，再修改命令中的sid即可。
