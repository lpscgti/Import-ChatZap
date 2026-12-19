# Atualização 1.7.1 — interpretador de conversas

A versão 1.7.1 corrige mensagens agrupadas e datas invertidas em arquivos com convenção mês/dia. O sistema analisa o TXT inteiro, reconhece dia/mês e mês/dia, e solicita confirmação quando não há evidências suficientes. Horários de 12 e 24 horas são admitidos. Marcadores explícitos de mídias omitidas são identificados, sem presumir que o anexo esteja disponível. A atualização não modifica os ZIPs originais.

Feche a ferramenta, faça backup integral da pasta e extraia a distribuição oficial sobre os arquivos da aplicação. Abra a conversa novamente; não é necessário excluir nem reimportar. Em caso de divergência, consulte Estatísticas e confira o TXT. Gere novamente PDFs afetados por interpretação antiga e preserve versões anteriores quando necessário.

A correção passou por testes automatizados do interpretador. O inicializador Windows e o motor de transcrição não foram alterados; a validação funcional em Windows permanece pendente antes da classificação como versão estável.
