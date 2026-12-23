# eAutus: estudo de caso

**Como transformei a rotina de uma secretaria judicial em regras testáveis e numa extensão de navegador.**

## Resumo

- **Meu papel:** levantei os requisitos, defini as regras de negócio e os critérios de aceite, e conduzi o desenvolvimento, os testes e a revisão de segurança e privacidade.
- **O que entreguei:** uma extensão de navegador que reúne o acervo da unidade, mostra os processos parados e tem 76 testes automatizados.
- **Cuidados:** LGPD, permissões mínimas, dados guardados no navegador e regras que podem ser explicadas.

![Painel do eAutus com o total do acervo, as faixas de dias parado e a lista de filas](imagens/painel-dados-ficticios.png)

*Painel da unidade em ambiente de demonstração. Todos os dados são fictícios.*

## O que é

O eAutus é uma extensão para Google Chrome que ajuda quem trabalha no PJe (Processo Judicial Eletrônico) a enxergar o acervo da unidade e os processos parados.

> Este repositório é um relato do projeto. Ele não contém o código-fonte nem dados de processos, partes ou usuários. Todos os exemplos são fictícios. O eAutus é um projeto independente, não é um produto oficial de tribunal nem do CNJ.

## O problema

No PJe, os processos de uma vara ficam espalhados em muitas filas de tarefa. Trabalhando na secretaria, eu via três dificuldades:

- não havia uma tela única que mostrasse há quantos dias cada processo estava parado;
- o mesmo processo podia aparecer em mais de uma fila, o que atrapalhava a contagem;
- filas de trabalho e filas de simples espera, como arquivo e suspensão, apareciam misturadas.

Antes da extensão, eu controlava prazos em planilhas com alerta visual para os casos mais antigos. Essa planilha virou o primeiro requisito do eAutus.

## Antes e depois

| Etapa | Antes | Com o eAutus |
| --- | --- | --- |
| Ver o acervo | Abrir uma fila por vez | Um painel reúne todas as filas do perfil |
| Achar processos parados | Comparar datas à mão | Dias parado calculados, com semáforo e filtros |
| Contar processos | Risco de contar duas vezes | Cada processo conta uma vez só |
| Trabalhar no PJe | O número não diz a urgência | Um selo mostra há quantos dias o processo está parado |
| Usar textos prontos | Copiar de arquivos soltos | Um atalho cola o modelo que a pessoa escolher |

![Lista de processos fictícios com um selo colorido que mostra há quantos dias cada um está parado](imagens/selos-dados-ficticios.png)

*Selos em uma tela simulada do PJe, com processos e partes fictícios.*

A tabela compara o modo de trabalhar. Não apresento aqui números de uso nem de resultado.

## Das regras aos testes

A parte mais importante foi transformar conhecimento de secretaria em regras que qualquer pessoa consiga ler, questionar e testar.

| Regra | Como funciona |
| --- | --- |
| Semáforo | 0 a 60 dias, normal. 61 a 99, atenção. 100 a 119, crítico. 120 ou mais, prioridade máxima |
| Dias parado | Conta do último movimento. Se não houver, conta da chegada à fila |
| Fila ativa | Se o nome da fila pede uma ação, ela é trabalho pendente, mesmo que fale em suspensão |
| Fila de espera | Arquivo, suspensão e remessa a outra instância ficam fora do acervo ativo |
| Sem duplicidade | Processo em duas filas conta uma vez |

Três exemplos de como uma regra vira caso de teste:

| Dado | Quando | Então |
| --- | --- | --- |
| O processo fictício `0000001-00.2026.8.99.9999` está em duas filas ativas | O painel monta o acervo | Ele aparece uma vez, com as duas filas indicadas |
| Uma fila se chama "Suspensão: verificar encerramento" | A regra classifica a fila | Ela conta como ativa, porque pede uma ação |
| Um processo está sem movimento há 120 dias | O semáforo é calculado | Ele entra em prioridade máxima |

O segundo exemplo mostra por que testar os casos ambíguos. Uma regra que só procurasse a palavra "suspensão" esconderia trabalho pendente.

## Testes

A versão 0.3.15 tem **76 testes automatizados, todos aprovados** na execução de 22/12/2026. Eles cobrem:

- regras do acervo, do semáforo e dos filtros;
- avisos, relatórios e histórico;
- configuração e backup, inclusive a recusa de arquivos inválidos;
- segurança, como permissões, mensagens internas e tratamento de texto antes de exibi-lo.

O projeto também tem um roteiro de teste no navegador, com um PJe simulado. Os dados dos testes são fictícios.

## Privacidade e segurança desde o desenho

- **Dados no navegador.** Não há servidor próprio nem telemetria.
- **Permissões mínimas.** A extensão só acessa os sites de que precisa. O acesso opcional é pedido no momento do uso.
- **A pessoa decide.** A extensão não assina nem movimenta processos. A única escrita no PJe é colar um modelo de texto quando a pessoa pede.
- **Guarda limitada.** O histórico e o registro de ações são apagados depois de um prazo definido.
- **Transparência.** Há termos de uso, política de privacidade e registro das ações.
- **Travas nos testes.** Uma permissão nova ou código carregado de fora faz o teste falhar.

## Onde entra a IA

O eAutus **não usa IA para analisar processos**. As classificações vêm de regras fixas, que dão sempre o mesmo resultado e podem ser explicadas. Escolhi esse caminho por causa da privacidade e da necessidade de conferir cada resposta.

Usei assistentes de IA, como o Claude e o Google Antigravity, **para desenvolver o projeto**. Meu papel foi:

1. descrever o problema e as regras com exemplos e exceções;
2. conferir as respostas com o conhecimento da rotina;
3. apontar erros e transformar as correções em novas regras e testes;
4. definir limites de privacidade e o que a ferramenta não pode fazer.

## Decisões de projeto

| Decisão | Motivo |
| --- | --- |
| Extensão de navegador, não robô de cliques | Usa o acesso da própria pessoa e depende menos da posição dos botões na tela |
| Regras fixas, não IA | Resultado explicável, repetível e sem envio de dados a terceiros |
| Módulos separados | Cada função pode ser ligada, desligada e testada à parte |
| Só leitura por padrão | Reduz o risco e mantém a decisão com a pessoa |

## O que aprendi

- Uma regra que parece óbvia na rotina costuma ter exceções, e são elas que merecem teste.
- Explicar por que o sistema chegou a um resultado é tão importante quanto acertar.
- Privacidade é mais simples quando entra no começo do projeto.

**Tecnologias:** JavaScript, Chrome Manifest V3, IndexedDB, testes com Node.js e Playwright.

**Métodos:** levantamento de requisitos, regras de negócio, histórias de usuário, critérios de aceite e registro de decisões.

---

**Ikaro Farache** · [LinkedIn](https://www.linkedin.com/in/ikarofarache)

© 2026 Ikaro Farache. Todos os direitos reservados.
