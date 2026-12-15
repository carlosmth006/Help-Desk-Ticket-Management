# Estudo de Caso: Impressora de Rede Não Imprime (Fila de Impressão Travada)

**Ticket:** #HD-2024-0203
**Categoria:** Hardware / Periféricos
**Prioridade:** Alta (urgência do setor jurídico, fechamento de contrato)
**Canal:** Chat + Acesso Remoto

## Sintoma Relatado
Três usuários do mesmo setor relataram que documentos enviados para a impressora de rede (HP LaserJet M605) ficavam "na fila" e nunca saíam fisicamente da impressora, mesmo após reiniciar os computadores.

## Informações Coletadas na Triagem
- Afeta múltiplos usuários, mesma impressora, mesmo momento
- Impressora exibida como "Online" no painel físico
- Nenhum trabalho de impressão aparece como erro explícito na fila do Windows
- Último reinício do servidor de impressão: mais de 60 dias atrás

## Hipóteses de Diagnóstico
1. Serviço de Spooler de Impressão travado no servidor
2. Driver corrompido causando job "fantasma" bloqueando a fila
3. Falha de comunicação de rede entre servidor e impressora
4. Problema físico na impressora (descartado — painel não mostra erro)

## Passos de Resolução
1. Acessei remotamente o servidor de impressão e abri os Serviços do Windows.
2. Identifiquei que o serviço "Spooler de Impressão" estava em execução, mas não respondia a novos comandos.
3. Parei o serviço, naveguei até a pasta `C:\Windows\System32\spool\PRINTERS` e removi manualmente os arquivos de job travados.
4. Reiniciei o serviço de Spooler.
5. Testei uma impressão de página de teste diretamente do servidor — sucesso.
6. Pedi aos três usuários que reenviassem os documentos — todos impressos normalmente.
7. Configurei um reinício automático semanal do serviço de Spooler via Agendador de Tarefas para prevenir recorrência.

## Causa Raiz
Um job de impressão corrompido (arquivo grande com imagem de alta resolução) travou o serviço de Spooler, bloqueando todos os jobs subsequentes na fila compartilhada.

## Solução Final
Reinício do serviço de Spooler após limpeza manual da fila, mais rotina automatizada de reinício preventivo.

## Tempo de Resolução
35 minutos

## Lições Aprendidas / Prevenção
Criei um artigo na base de conhecimento com o procedimento de "limpeza de fila travada" para que outros técnicos do time resolvam casos semelhantes sem precisar escalar.
