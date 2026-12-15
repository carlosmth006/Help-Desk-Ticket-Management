# Estudo de Caso: Usuário Bloqueado Após Tentativas de Login Malsucedidas

**Ticket:** #HD-2024-0289
**Categoria:** Acesso e Contas / Active Directory
**Prioridade:** Alta (usuário sem acesso ao sistema no início do expediente)
**Canal:** Telefone

## Sintoma Relatado
Usuário relatou não conseguir fazer login na estação de trabalho nem no e-mail corporativo, recebendo a mensagem "Esta conta foi bloqueada temporariamente devido a excesso de tentativas de login incorretas".

## Informações Coletadas na Triagem
- Usuário confirmou ter trocado a senha do celular pessoal recentemente e suspeitava de confusão de credenciais
- Último login bem-sucedido: dia anterior, sem problemas
- Nenhuma tentativa de acesso suspeita reportada por outros sistemas de segurança

## Hipóteses de Diagnóstico
1. Bloqueio automático por política de conta após múltiplas tentativas com senha incorreta
2. Dispositivo móvel sincronizando e-mail com senha antiga, gerando tentativas repetidas em segundo plano
3. Possível tentativa de acesso não autorizado (descartado após checagem de logs)

## Passos de Resolução
1. Verifiquei no Active Directory Users and Computers que a conta estava com o status "Locked out".
2. Consultei o Visualizador de Eventos do Controlador de Domínio e identifiquei múltiplas tentativas de login vindas do celular do próprio usuário.
3. Confirmei com o usuário que o celular ainda estava configurado com a senha antiga para sincronizar o e-mail corporativo.
4. Desbloqueei a conta diretamente no Active Directory.
5. Orientei o usuário a atualizar a senha salva no celular antes de tentar logar novamente na estação de trabalho.
6. Acompanhei o login bem-sucedido por telefone.

## Causa Raiz
O celular do usuário tentava sincronizar e-mail repetidamente com a senha antiga, acionando a política de bloqueio automático após 5 tentativas incorretas consecutivas.

## Solução Final
Desbloqueio da conta no Active Directory e atualização da senha salva no dispositivo móvel do usuário.

## Tempo de Resolução
20 minutos

## Lições Aprendidas / Prevenção
Esse é um padrão recorrente após trocas de senha. Sugeri à equipe incluir um lembrete automático por e-mail orientando usuários a atualizar a senha em todos os dispositivos sincronizados sempre que a senha corporativa for alterada.
