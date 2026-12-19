# Import-ChatZap 1.7 — Manual operacional
Lindembergue Pereira — LP - Suporte, Consultoria e Gestão de TI | https://lpsuporteegti.com.br

## 1. Objetivo e requisitos
Visualização, organização, pesquisa, exportação PDF, verificação SHA-256 e transcrição local de conversas exportadas. Windows x64, Chrome ou Edge, diretório gravável, espaço em disco para ZIPs e modelos opcionais. Não exige instalação convencional nem login no WhatsApp. O motor necessita de download inicial; a operação posterior é local. A aplicação não certifica autenticidade nem substitui procedimentos periciais.

## 2. Exportar a conversa do WhatsApp
**Android:** abra a conversa, toque nos três pontos, selecione Mais > Exportar conversa (a nomenclatura pode variar) e escolha Incluir mídia, se necessário. No menu de compartilhamento, selecione o aplicativo de e-mail ou salve o arquivo em local controlado. **iPhone:** abra a conversa, toque no nome do contato/grupo, localize Exportar conversa, escolha anexar mídia ou sem mídia e selecione o destino. Os limites e o formato da exportação variam conforme versão e plataforma; nem toda conversa exportada inclui o histórico completo. Quando o aplicativo entregar TXT e mídias separados em vez de ZIP, preserve os originais e registre a forma de aquisição antes de criar uma cópia ZIP para consulta.

**Não existe uma exportação que torne a conversa inalterável.** Não abra e resalve TXT, não modifique nomes ou mídias dentro do ZIP. Registre dispositivo, conta declarada, data/hora e fuso, operador, método e limitações. Para uso pericial, preserve a fonte de aquisição e o dispositivo conforme o procedimento aplicável; obtenha hash o mais próximo possível da aquisição e armazene uma cópia independente da referência.

## 3. Envio por e-mail e download no PC
1. Envie somente a destinatário autorizado e confira o endereço. Não use grupos ou repositórios públicos. O e-mail gera uma cópia e não autentica o conteúdo da conversa. Preserve a mensagem original com anexos e metadados relevantes (EML, quando disponível).
2. No computador, abra o e-mail e baixe o ZIP original; não descompacte para editar. Se o arquivo exceder o limite de anexos, use transferência local por cabo/armazenamento controlado ou meio autorizado com controle de acesso. Não presuma que todo serviço aceita 10 GB por anexo. Não exponha links públicos.
3. Calcule o hash da origem, quando possível, e compare com o hash da cópia recebida. No PowerShell: `Get-FileHash -Algorithm SHA256 -LiteralPath 'C:\Evidencias\Conversa.zip'`. Registre o resultado e a data. Se divergir, preserve ambos e investigue antes de prosseguir. Faça cópia de trabalho, proteja o original contra alterações e registre transferências.

## 4. Iniciar e importar
Extraia o pacote integral em pasta local NTFS/exFAT. Execute `Import-ChatZap.exe`. A raiz é identificada automaticamente. Mantenha a janela do executável aberta. Clique em Importar conversa, selecione ZIP(s). A ferramenta copia, verifica duplicidade e organiza automaticamente. O arquivo na origem fica intacto. Na primeira abertura, informe o proprietário declarado e, se desejar, apelidos (apenas visualização). Não inclua evidências na pasta de demonstração compartilhada.

## 5. Consultar, pesquisar e navegar
Use a lista de conversas e a lupa do cabeçalho. Informe palavra, participante ou intervalo inclusivo de datas. Atalhos 7/30 dias e mês usam a última data registrada. Navegue por páginas de resultados. Sem filtro, o histórico não é truncado; as mensagens são exibidas em janelas por desempenho. Galeria permite localizar e salvar mídias; estatísticas apresentam contagens interpretadas. Nomes amigáveis não alteram o TXT. Use o modo técnico para mostrar nomes interpretados do TXT.

## 6. Preparar e utilizar transcrição
Feche o programa e execute `Preparar-Transcricao.cmd`. Opção 1 Turbo (Rápido e Normal), 2 Completo (Turbo, Alta precisão, Comparação), 3 Base. Consulte `motor-transcricao/LEIA-ME.md` para erro 503, cache e preparação offline. Não pule hashes. Depois de preparar, use um intervalo curto para validar com áudio real. Na janela de exportação, marque transcrição e selecione Rápido (menos esforço), Normal (padrão), Alta precisão, Comparação (dois modelos), ou Base. O vocabulário regional é contextualização, não treinamento específico. Tratamento de ruído/VAD podem omitir ou distorcer fala; mantenha desativados quando não necessários. Resultados anteriores são reutilizados quando parâmetros e hashes correspondem. Reprocessamento é opcional. O remetente interpretado não equivale à identidade de quem fala. Revise cada trecho, ouvindo a fonte; indique inaudível quando necessário. Registre o responsável; a revisão não apaga o automático.

## 7. Exportação PDF
Clique no documento do cabeçalho. Escolha conversa completa, filtros ativos ou intervalo independente de datas. Confira quantidade de mensagens e áudios, marque imagens ou transcrição se desejar. Escolha o perfil e revisão. Aguarde o processamento, ou cancele. Na janela do navegador escolha Salvar como PDF. Mídias são referenciadas, não embutidas como áudio/vídeo reproduzível. O documento é representação derivada, identifica data/hora, remetente e referências; transcrições e revisões aparecem separadamente. Confira todo o PDF e registre filtros. Créditos da ferramenta são separados do conteúdo analisado.

## 8. Integridade e perícia
Use o escudo, faça verificação completa e exporte relatório JSON/PDF. O SHA-256 inicial registra a cópia importada; referência posterior não comprova o estado anterior. Correspondente significa igualdade com uma referência, não autoria/autenticidade do conteúdo. Em divergência, não substitua a referência. Salve o TXT original quando necessário, preserve relatório fora da pasta e compare independentemente. Relatórios não possuem assinatura digital nem carimbo independente; cadeia de custódia precisa ser documentada por procedimento externo. A ferramenta não confirma identidade dos falantes, completude da exportação ou validade jurídica isoladamente.

## 9. Atualizar, proteger e resolver problemas
Feche a aplicação; faça backup integral de `conversas/`, `dados/`, `wallpapers/` e `motor-transcricao/`. Extraia a distribuição oficial sobre o diretório existente. Não sobrescreve os dados operacionais por padrão, pois não estão no pacote. Execute o preparador se necessário. Use permissões, criptografia do volume e armazenamento seguro; senha da interface não criptografa. FAT32 não suporta arquivo individual de 4 GiB. ZIP64 não tem limite fixo imposto ao ZIP, mas memória, disco, codecs, quantidade de mensagens e navegador limitam operações. Se o navegador não abrir, use URL local exibida; não compartilhe essa URL. Não execute duas instâncias na mesma pasta.

## 10. Sobre e apoio voluntário
Desenvolvido por Lindembergue Pereira, LP - Suporte, Consultoria e Gestão de TI, Bom Jesus da Lapa – BA. Aplicação gratuita, independente de WhatsApp/Meta. Visite https://lpsuporteegti.com.br/sobre-nos. Se desejar apoiar manutenção, Pix `24419477000174`. Confira o beneficiário no banco. A doação não é requisito de uso.

Versão candidata à distribuição pública; o teste do reconhecimento real e do preparador Windows precisa ser concluído antes do anúncio como versão estável.
