# Estudo de Caso: Lentidão Extrema Após Atualização do Windows

**Ticket:** #HD-2024-0356
**Categoria:** Performance / Sistema Operacional
**Prioridade:** Média
**Canal:** Acesso Remoto (TeamViewer)

## Sintoma Relatado
Usuário relatou que, após uma atualização automática do Windows durante a noite, o notebook ficou extremamente lento, travando ao abrir qualquer programa e levando mais de 5 minutos para inicializar completamente.

## Informações Coletadas na Triagem
- Atualização instalada: cumulative update do Windows 11, na noite anterior
- Uso de CPU em repouso: constantemente acima de 90%
- Disco: HD mecânico (não SSD), uso em 100% segundo o Gerenciador de Tarefas
- Nenhuma instalação de software novo reportada pelo usuário

## Hipóteses de Diagnóstico
1. Processo de otimização pós-atualização (indexação, compactação de arquivos) ainda em execução em segundo plano
2. Atualização incompatível com hardware mais antigo (HD mecânico)
3. Malware ou processo não autorizado consumindo recursos (verificado e descartado)
4. Falha real na instalação da atualização

## Passos de Resolução
1. Abri o Gerenciador de Tarefas e identifiquei que o processo "Compactação de Memória" e o serviço de indexação do Windows Search estavam consumindo a maior parte da CPU e do disco.
2. Verifiquei no Visualizador de Eventos que a atualização havia desativado a indexação durante a instalação, e o sistema estava reconstruindo o índice de busca do zero.
3. Pausei temporariamente o serviço "Windows Search" para confirmar que a lentidão estava diretamente relacionada a ele.
4. Como o notebook usa HD mecânico, orientei o usuário a deixar o equipamento ligado e conectado à energia durante a madrugada seguinte, para permitir que o processo de reindexação terminasse sem impactar o uso diário.
5. No dia seguinte, confirmei via acesso remoto que o uso de CPU e disco havia normalizado.
6. Recomendei a troca do HD mecânico por um SSD como melhoria de longo prazo, registrada como solicitação de upgrade de hardware.

## Causa Raiz
A atualização do Windows reconstruiu o índice de busca do zero, e a combinação desse processo pesado com um disco rígido mecânico lento gerou uso de recursos próximo ao limite por várias horas.

## Solução Final
Processo de reindexação concluído sem intervenção destrutiva; recomendação de upgrade de hardware registrada para resolver a causa estrutural do problema.

## Tempo de Resolução
Diagnóstico em 25 minutos; resolução completa em 24 horas (tempo de processamento em segundo plano)

## Lições Aprendidas / Prevenção
Antes de reinstalar o sistema ou reverter atualizações, vale sempre verificar o Gerenciador de Tarefas para identificar se a lentidão é causada por um processo temporário do próprio Windows, evitando ações desnecessárias e mais demoradas.
