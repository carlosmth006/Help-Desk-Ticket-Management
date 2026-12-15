# Estudo de Caso: Conexão Wi-Fi Intermitente em Notebook Corporativo

**Ticket:** #HD-2024-0147
**Categoria:** Rede / Conectividade
**Prioridade:** Média
**Canal:** Telefone + Acesso Remoto (AnyDesk)

## Sintoma Relatado
Usuária do setor financeiro relatou que seu notebook perdia a conexão Wi-Fi a cada 10–15 minutos, exigindo desconectar e reconectar manualmente para voltar a navegar. O problema começou após uma atualização automática do driver de rede pelo Windows Update.

## Informações Coletadas na Triagem
- Sistema operacional: Windows 11 Pro
- Adaptador de rede: Intel Wi-Fi 6 AX201
- O problema ocorre apenas neste notebook; outros dispositivos na mesma rede funcionam normalmente
- Sinal de Wi-Fi exibido como "forte" no momento das quedas
- Nenhuma mudança recente no roteador ou no provedor de internet

## Hipóteses de Diagnóstico
1. Driver de rede desatualizado ou corrompido após atualização automática
2. Configuração de economia de energia desligando o adaptador de rede
3. Interferência de canal Wi-Fi ou sobreposição de redes próximas
4. Problema físico no adaptador (descartado após testes)

## Passos de Resolução
1. Verifiquei o Gerenciador de Dispositivos e identifiquei um aviso no driver do adaptador de rede.
2. Abri as Propriedades de Energia do adaptador e constatei que a opção "Permitir que o computador desligue este dispositivo para economizar energia" estava marcada.
3. Desmarquei essa opção e desativei o modo de economia de energia agressivo no Plano de Energia do Windows.
4. Executei `ipconfig /release` e `ipconfig /renew` para forçar nova atribuição de IP.
5. Atualizei o driver do adaptador diretamente pelo site do fabricante (Intel), em vez de depender do Windows Update.
6. Monitorei a conexão por 45 minutos em chamada remota para confirmar estabilidade.

## Causa Raiz
O driver instalado automaticamente pelo Windows Update tinha um bug conhecido de gerenciamento de energia, fazendo o adaptador entrar em modo de suspensão mesmo com tráfego ativo.

## Solução Final
Driver atualizado para a versão estável do fabricante e configurações de economia de energia do adaptador ajustadas para não desligar automaticamente.

## Tempo de Resolução
55 minutos

## Lições Aprendidas / Prevenção
Documentei o problema na base de conhecimento interna, recomendando verificar as configurações de energia do adaptador de rede como primeiro passo em casos similares, antes de assumir problema de driver ou hardware.
