# Preparar e recuperar a transcrição — versão 1.7

## Preparação normal
1. Feche o Import-ChatZap e outras transcrições. Mantenha cópia de segurança da pasta atual.
2. Execute `Preparar-Transcricao.cmd` (sem precisar de administrador). Escolha 1 Turbo (Rápido/Normal), 2 Completo (Turbo + Large V3) ou 3 Base (leve). Para 32 GB de RAM e 6 CPUs lógicas, a opção 2 é razoável; faça teste inicial pequeno. Reserve vários GB livres para cache, instalação e backups.
3. O script verifica versões/hashes, reutiliza componentes compatíveis, tenta baixar por curl.exe (até três vezes) e depois Invoke-WebRequest (até três vezes). O erro HTTP 503 indica indisponibilidade de serviço/intermediário. A espera entre tentativas é progressiva. Não troque a URL por fontes desconhecidas.
4. Pacotes baixados e conferidos são mantidos em `motor-transcricao/downloads-verificados`. Se houver falha mais adiante, os arquivos completos conferidos continuam no cache; downloads parciais não são retomados. Instalações anteriores só são substituídas após preparo e conferência dos novos componentes; backups ficam em `backup-*`. Não apague os backups antes de testar.
5. Abra o programa, exporte um intervalo pequeno com áudio. Confirme a reprodução e transcrição real. Use Normal, Rápido para menor esforço, Alta precisão ou Comparação quando necessário.

## Se o erro 503 persistir: preparação manual/offline
O endereço e hash do Whisper v1.7.6 foram conferidos na página oficial: https://github.com/ggml-org/whisper.cpp/releases/expanded_assets/v1.7.6 . O SHA-256 esperado é `0d2eca299c248f965bd0341bcb219db4b433c7f0c0ce2200d4df85765e8156a9`.

Crie `motor-transcricao/downloads-manuais/` e obtenha os arquivos abaixo diretamente nas fontes oficiais (use navegador ou outro computador/rede confiável). Salve com os nomes EXATOS, sem descompactar. Não use ZIP baixado de site não oficial. O script confere os hashes fixados dos modelos e do Whisper.

| Arquivo | Download |
|---|---|
| whisper-bin-x64.zip | https://github.com/ggml-org/whisper.cpp/releases/download/v1.7.6/whisper-bin-x64.zip |
| ffmpeg-release-essentials.zip | https://www.gyan.dev/ffmpeg/builds/ffmpeg-release-essentials.zip |
| ffmpeg-release-essentials.zip.sha256 | https://www.gyan.dev/ffmpeg/builds/ffmpeg-release-essentials.zip.sha256 |
| ggml-large-v3-turbo-q5_0.bin | https://huggingface.co/ggerganov/whisper.cpp/resolve/fb5ed9369c26eaf08392504d8446da431e0fffb9/ggml-large-v3-turbo-q5_0.bin |
| ggml-large-v3-q5_0.bin | https://huggingface.co/ggerganov/whisper.cpp/resolve/fb5ed9369c26eaf08392504d8446da431e0fffb9/ggml-large-v3-q5_0.bin |
| ggml-base.bin (somente Base) | https://huggingface.co/ggerganov/whisper.cpp/resolve/fb5ed9369c26eaf08392504d8446da431e0fffb9/ggml-base.bin |
| ggml-silero-v5.1.2.bin | https://huggingface.co/ggml-org/whisper-vad/resolve/e5614ed76a5dd4b03fad5068c89efcd2617a9d1e/ggml-silero-v5.1.2.bin |

Obtenha o FFmpeg e seu checksum no mesmo momento e confira a origem: o pacote é atualizado pelo distribuidor. Um checksum fornecido manualmente é confiável apenas se obtido na fonte oficial e por canal confiável; um checksum de atacante não autentica o binário. Não pule a validação de SHA-256.

No CMD aberto na raiz da aplicação:

```bat
Preparar-Transcricao.cmd -Pacote Completo -Offline
```

Para instalação parcial, escolha `Turbo` ou `Base` conforme arquivos disponíveis. O modo offline permite usar componentes já preparados, cache verificado e arquivos manuais; se faltar algo, informa o URL necessário. Sem `-Offline`, baixa somente o que faltar. `-Atualizar` força revalidação/reinstalação da versão fixada do Whisper e do FFmpeg, não busca automaticamente a versão mais nova do Whisper. `-RemoverLegados` move Base para backup se não selecionado. Não remova arquivos de `conversas/` ou `dados/`.

## Diagnóstico
- HTTP 503/429, falha DNS ou TLS: tente outra rede confiável, verifique status do GitHub e proxy/firewall com o responsável. Não desative segurança. https://www.githubstatus.com/
- SHA-256 divergente: remova apenas a cópia incorreta em downloads-manuais, baixe novamente; a preparação não executa arquivo com hash divergente.
- Falta de DLL/CPU incompatível/política de execução: verifique o erro do Whisper ou FFmpeg; não contorne controle administrativo. Se necessário use um computador compatível ou solicite ao administrador aprovação dos binários.
- Espaço insuficiente: use NTFS/exFAT com espaço livre; o cache é adicional aos componentes ativos e backups. Cache manual e verificado pode ser apagado após instalação bem-sucedida, com aplicativo e preparador fechados. A exclusão fará novo download quando necessário. Mantenha os backups até validar.
- O preparador é Windows PowerShell 5.1+. Esta revisão foi analisada e compilada a aplicação, mas o preparador e reconhecimento real não foram executados no Windows neste ambiente. Não confunda status “motor presente” com validação da transcrição.
