# Componentes de terceiros e avisos de licença

## Incluídos na distribuição
- Executável compilado com Go 1.23.2 e biblioteca padrão Go, sob licença BSD de três cláusulas. O texto de licença da distribuição Go empregada está em `third-party/Go-LICENSE.txt`. A aplicação não importa módulos Go externos.
- HTML/CSS/JavaScript próprios; APIs nativas do Chrome/Edge e Windows. Navegadores não são distribuídos pela aplicação. Logomarca e ICO fornecidos pelo responsável; conferir autorização marcária antes de publicação ampla.

## Obtidos diretamente de fornecedores pelo preparador (não incluídos no ZIP público)
- Whisper.cpp v1.7.6 CPU x64 — MIT: https://github.com/ggml-org/whisper.cpp/blob/v1.7.6/LICENSE ; binário e hashes: https://github.com/ggml-org/whisper.cpp/releases/expanded_assets/v1.7.6 .
- Whisper — pesos originais OpenAI e conversões GGML: MIT conforme projeto upstream https://github.com/openai/whisper/blob/main/LICENSE ; conversões e revisões: https://huggingface.co/ggerganov/whisper.cpp .
- Silero VAD 5.1.2 — projeto upstream MIT: https://github.com/snakers4/silero-vad ; conversão: https://huggingface.co/ggml-org/whisper-vad . Verifique os avisos da revisão efetivamente baixada.
- FFmpeg Essentials Windows x64 — a licença efetiva depende das opções de compilação, podendo ser GPL ou LGPL; consulte `ffmpeg.exe -L` e a licença dentro do ZIP original. Fornecedor: https://www.gyan.dev/ffmpeg/builds/ ; projeto e requisitos: https://ffmpeg.org/legal.html .

O preparador preserva o ZIP original das distribuições dos executáveis. Não publique um pacote contendo binários, DLLs ou modelos externos sem conferir as licenças, avisos, disponibilidade do código correspondente e demais obrigações da distribuição exata. Não altere a titularidade ou licenças de terceiros.

WhatsApp e Meta são marcas de seus respectivos titulares. Import-ChatZap é independente e não é oficialmente associado, patrocinado ou aprovado por essas empresas.
