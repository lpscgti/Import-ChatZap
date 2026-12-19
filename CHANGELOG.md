# Histórico de versões
## 1.7.1 — correção do interpretador (16/12/2026)
- Detecta DD/MM e MM/DD com evidências de todo o TXT; pede confirmação quando necessário; registra convenção em estatísticas e PDF.
- Corrige agrupamentos e inversões de datas; identifica marcadores explícitos de mídias omitidas e preserva legendas.
- Reindexa conversas antigas ao reabrir, preservando configurações e ZIPs.
- Executável e motor de transcrição da 1.7.0 mantidos. Testes e instruções em docs/CORRECAO_IMPORTACAO_1.7.1.md.

## 1.7.0 — edição pública candidata (11/12/2026)
- Preparador resiliente: curl com três tentativas, PowerShell com três tentativas, espera progressiva, cache SHA-256, pasta de downloads manuais e modo offline, proteção contra dois preparadores simultâneos e teste de inicialização do Whisper antes de substituir componentes. Mantém versões anteriores em backup; a atualização é transacional na medida prevista pelo script.
- Autoria, copyright, propriedades PE/Windows, apresentação Sobre, doação Pix opcional, créditos nos PDFs de conversa e integridade.
- Pacotes público e privado separados, licença freeware, avisos de terceiros, manual, política de segurança e roteiro de lançamento.
- Sem alteração no algoritmo de transcrição ou na lógica de ZIP64 da versão 1.6. Não há medição nova de desempenho ou precisão do Whisper real. Testes reais no Windows e verificação de marca/licença permanecem pendentes antes de lançamento estável.

## 1.6 — perfis Turbo/Large V3/Base, VAD, vocabulário regional, revisão, pesquisa e PDF por intervalo.
## 1.5 — motor local Whisper.cpp/FFmpeg e exportação com transcrição.
## 1.4 — ZIP64 e remoção de limites fixos de tamanho de conversa.
## 1.3 — identidade visual, hashes, referências e relatórios técnicos.
## 1.2 — importação automática de ZIPs e deduplicação.
## 1.1 — executável portátil, raiz automática, servidor loopback.
## 1.0 — visualização local, mídia, filtros e configurações.
