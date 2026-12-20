# Fundamentos de segurança

Esta referência reúne conceitos para apoiar análises defensivas. A classificação de uma falha depende do contexto, das evidências e dos critérios usados pela organização; não substitui a validação técnica.

## Vulnerabilidade

Vulnerabilidade é uma fraqueza em software, hardware, configuração, processo ou controle que pode ser usada para comprometer uma propriedade de segurança. Pode surgir, por exemplo, de tratamento inadequado de entradas, permissões excessivas, componentes desatualizados ou configurações inseguras.

Uma vulnerabilidade identificada não significa, por si só, que houve exploração. Diferencie a fraqueza observada, a possibilidade de abuso e a evidência de que alguém realmente a explorou. Registre o ativo, a condição necessária, a evidência e as limitações da análise. CWE ajuda a nomear classes de fraqueza; CVE identifica vulnerabilidades divulgadas em produtos específicos.

## Ameaça

Ameaça é uma circunstância, evento ou agente capaz de causar dano a um ativo. A análise considera quem ou o que poderia agir, seus objetivos e capacidades, os caminhos disponíveis e as condições do ambiente. Uma ameaça não é automaticamente um ataque em curso.

## Risco

Risco expressa a possibilidade de uma ameaça explorar uma vulnerabilidade e produzir consequências. Avalie probabilidade e impacto com evidências e contexto: exposição, alcançabilidade, pré-condições, privilégios, controles existentes, dados afetados e alcance potencial. Use a metodologia definida pela organização; sem ela, explique uma avaliação qualitativa e suas incertezas.

Não confunda risco com severidade técnica, nem apresente uma pontuação como fato sem indicar a escala e os dados usados. Priorize riscos que possam afetar ativos importantes e cuja causa possa ser corrigida de forma confiável.

## Tríade CIA

A tríade CIA descreve três objetivos fundamentais da segurança da informação:

- **Confidencialidade:** somente pessoas, sistemas e processos autorizados acessam a informação. Exposição indevida de dados é uma violação de confidencialidade.
- **Integridade:** dados e sistemas permanecem corretos, completos e protegidos contra alteração não autorizada. Modificação ou exclusão indevida afeta a integridade.
- **Disponibilidade:** serviços e informações ficam acessíveis quando necessários a usuários autorizados. Interrupções, degradação ou indisponibilidade afetam a disponibilidade.

Uma falha pode atingir mais de uma dimensão. Descreva o efeito demonstrável ou plausível, sem exagerar o impacto.

## Boas práticas de segurança

- **Menor privilégio:** conceda a usuários, serviços e processos somente as permissões necessárias; revise e remova acessos que não são mais necessários.
- **Validação e uso seguro de dados:** valide dados conforme regras de negócio, mas use controles próprios do contexto. Para SQL, prefira consultas parametrizadas; validação de entrada não substitui parametrização.
- **Autenticação e senhas:** use mecanismos de hash de senha apropriados, proteja credenciais, aplique controles de sessão e não registre segredos em logs ou repositórios.
- **Atualizações e dependências:** mantenha sistemas e bibliotecas suportados, acompanhe avisos do fornecedor e planeje atualizações com testes e reversão.
- **Configuração segura:** desative serviços desnecessários, reduza exposição de rede, restrinja administração e use configurações seguras adequadas ao ambiente.
- **Proteção de dados:** colete e retenha apenas o necessário; aplique controle de acesso, criptografia quando apropriada e descarte seguro.
- **Tratamento de erros e logs:** evite expor detalhes internos ao usuário; mantenha registros úteis para auditoria sem incluir senhas, tokens ou dados sensíveis desnecessários.
- **Testes e revisão:** inclua revisão de código, testes de segurança e regressão ao longo do desenvolvimento. Faça verificações ativas somente em ativos e escopos autorizados.
- **Resposta e recuperação:** mantenha backups protegidos, monitore eventos relevantes e defina responsáveis e procedimentos para responder a incidentes.
- **Autorização e escopo:** confirme propriedade ou autorização explícita antes de acessar, testar, escanear ou alterar sistemas. Respeite limites e horários acordados; não presuma autorização por estar em um laboratório ou rede acessível.

Use recomendações proporcionais ao risco e ao contexto. Prefira corrigir a causa raiz, valide mudanças em ambiente apropriado e registre claramente o que foi verificado e o que ainda requer execução manual.
