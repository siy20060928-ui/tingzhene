# 听着呢 · SenseVoice 本地转写

完整解压后打开 tingzheni-trial.html。发布时将全部文件放到 GitHub Pages 发布根目录，模型分片先传，HTML 最后传。识别在设备上运行。停顿时输出带标点的片段；已有音频可重新转写。旧版 Zipformer 的中文术语加权仅适用于旧模型。

使用 FunAudioLLM/SenseVoiceSmall（https://huggingface.co/FunAudioLLM/SenseVoiceSmall ）与 sherpa-onnx v1.12.20 官方 WebAssembly VAD + ASR 发行包（https://github.com/k2-fsa/sherpa-onnx/releases/tag/v1.12.20 ）。权重未修改，改为 gzip 分片并在浏览器工作线程内运行。程序包包含 Silero VAD（https://github.com/snakers4/silero-vad ）。
