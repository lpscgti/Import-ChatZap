# Import-ChatZap

**Visualização, transcrição e análise técnica de conversas exportadas do WhatsApp.**

![Import-ChatZap](img/logo.png)

Aplicação gratuita e portátil para Windows x64, desenvolvida por **Lindembergue Pereira**, LP - Suporte, Consultoria e Gestão de TI, Bom Jesus da Lapa – Bahia, Brasil.

## Download
Acesse [Releases oficiais](https://github.com/lpscgti/Import-ChatZap/releases) e baixe o ZIP portátil em Assets. A versão 1.7.1 é uma revisão candidata à distribuição: valide o motor de transcrição no seu ambiente. Não é necessário baixar o arquivo “Source code” automático do GitHub. Confira SHA-256 antes de extrair.

## Recursos
- Importação de ZIP/ZIP64, sem limite fixo imposto ao ZIP; mensagens e mídias em interface familiar.
- Detecção automática da convenção de data (dia/mês ou mês/dia), com confirmação se ambígua; leitura de horários de 12/24 horas.
- Pesquisa por participante, texto e intervalo de datas, galeria e estatísticas.
- PDF com intervalo independente, transcrição local de áudio em português, perfis Rápido/Normal/Alta precisão/Comparação/Base e revisão preservada separadamente.
- Hash SHA-256 do ZIP e membros, referências de integridade e relatórios técnicos.
- Processamento local, sem envio das conversas a serviços externos; internet apenas para preparação opcional de componentes e links acionados pelo usuário.

## Usar
1. Extraia o ZIP completo em uma pasta gravável do Windows x64.
2. Execute Import-ChatZap.exe (Chrome/Edge necessário).
3. Importe o ZIP exportado, declare o proprietário e use pesquisa, mídia e exportação.
4. Para transcrever, feche o programa, execute Preparar-Transcricao.cmd e escolha os componentes. Se ocorrer HTTP 503, consulte o guia de preparação manual.

[Manual operacional](docs/MANUAL_OPERACIONAL_1.7.md) · [Preparação e erro 503](docs/PREPARAR_TRANSCRICAO.md) · [Histórico](CHANGELOG.md) · [Atualização 1.7.1](docs/ATUALIZACAO_1.7.1.md)

## Privacidade e limites
O ZIP original não é modificado. Transcrições são derivadas e podem conter erros. Hash de referência não comprova autenticidade, completude, identidade dos falantes ou validade jurídica. A ferramenta auxilia análise e perícia; não é certificada nem substitui coleta e cadeia de custódia formal. Não publique dados reais em Issues.

## Autor e licença
Copyright © 2026 Lindembergue Pereira. Uso gratuito conforme [licença](LICENSE.md), inclusive profissional; código Go de desenvolvimento não é disponibilizado neste repositório público. Consulte [avisos de terceiros](THIRD-PARTY-NOTICES.md) e [segurança](SECURITY.md).

Site oficial: https://lpsuporteegti.com.br | Sobre: https://lpsuporteegti.com.br/sobre-nos

**Faça uma doação voluntária:** Pix `24419477000174`. Confira o beneficiário antes de confirmar. A doação não condiciona nenhuma funcionalidade.

Projeto independente, sem vínculo oficial com WhatsApp/Meta.
