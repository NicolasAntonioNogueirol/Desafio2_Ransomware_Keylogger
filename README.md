# Desafio de Projeto 2: Simulando Malware de Captura de Dados em Python

Relatório do desafio "Simulando um Malware de Captura de Dados Simples em Python e Aprendendo a se Proteger" (Santander Cyber-segurança / DIO).

> **Aviso ético e legal:** todo o trabalho foi feito em ambiente controlado e isolado (máquina virtual), com arquivos de teste e uma conta de e-mail de teste criada só para o exercício. Nenhum dado real de terceiros foi usado, e nenhum sistema que não seja de minha propriedade foi afetado. Os scripts não são distribuídos neste repositório.

As capturas de tela marcadas como "exemplo do curso" são do material da DIO e aparecem aqui apenas como referência. As demais são do meu laboratório.

## 1. Objetivo

Entender, na prática, como funcionam dois tipos de malware (ransomware e keylogger), reconhecer os sinais de cada um e documentar medidas de defesa. O foco é o entendimento: o que cada parte do ataque faz e por que a defesa funciona.

## 2. Ambiente

- Editor: Visual Studio Code, instalado por mim, já que o curso não explicava essa etapa.
- Linguagem: Python, também instalado manualmente.
- Estrutura de pastas: uma pasta `Malware`, criada como no vídeo do curso, com a subpasta `teste_files` para os arquivos de teste, e uma pasta `KeyLogger` para o segundo exercício.
- Bibliotecas usadas: `cryptography` (criptografia simétrica, com o módulo Fernet), `os` (navegação de pastas), `pynput` (captura de teclas), `smtplib` e `email.mime` (envio de e-mail) e `threading.Timer` (agendamento).

## 3. Teoria antes da prática

**O que é malware.** Software feito para causar dano, prejudicar um usuário, espionar ou atrapalhar o funcionamento de um sistema. Lembrei do Morris Worm, que já tinha visto antes, como exemplo histórico de como um código pode se espalhar e causar estrago em grande escala.

![Definição de malware no material do curso](images/01-curso-definicao-malware.png)

*Exemplo do curso: definição de malware.*

![Exemplos de malware no material do curso](images/02-curso-exemplos-malware.png)

*Exemplo do curso: vírus, worm, spyware e trojan, com keylogger e ransomware como exemplos de cada categoria.*

**Ransomware.** Criptografa os arquivos da vítima e exige pagamento para devolver o acesso. Hoje é um dos tipos mais danosos porque pode paralisar organizações inteiras. As formas mais comuns de entrada são engenharia social, links maliciosos e scripts escondidos em arquivos aparentemente inofensivos.

![Como malwares entram nos computadores das vítimas](images/03-curso-como-malware-entra.png)

*Exemplo do curso: a pergunta que introduz os vetores de entrada.*

**Keylogger.** Registra o que é digitado no teclado, o que expõe senhas, mensagens e pesquisas feitas na internet.

**Por que a criptografia torna o ataque eficaz.** Sem a chave, o conteúdo criptografado é ilegível. Por isso, na prática, a chave é o ponto central: quem a controla controla a recuperação dos dados. Por isso também a recomendação de rodar esse tipo de teste somente dentro de uma máquina virtual.

## 4. Parte 1: Ransomware simulado

**Preparação.** Criei a pasta de testes com arquivos fictícios, incluindo um arquivo chamado `dados_confidenciais` com conteúdo aleatório, igual ao exemplo do curso.

![Exemplo do curso: pasta de teste e arquivo senhas.txt criados no VS Code](images/05-curso-construindo-ambiente.png)

*Exemplo do curso: montagem do ambiente de teste. No vídeo, a senha de teste foi criada com o ano 2025.*

![Pasta Malware no VS Code com o arquivo senhas.txt](images/04-pasta-malware-vscode.png)

*Minha pasta de teste, criada no mesmo formato.*

![Arquivo senhas.txt com senha de teste de 2026](images/06-senhas-txt-2026.png)

*Minha versão do mesmo arquivo, com o ano 2026. A senha é um valor de teste do laboratório.*

![Arquivo dados_confidenciais com conteúdo aleatório](images/07-dados-confidenciais.png)

*Arquivo de teste antes da execução do script.*

**Construção do script.** O script foi montado em partes:

1. Geração de uma chave de criptografia, salva em arquivo separado. Sem esse arquivo, a recuperação não é possível.
2. Carregamento da chave salva, para reutilizá-la depois.
3. Criptografia de um único arquivo: o arquivo original é lido, criptografado e sobrescrito com o conteúdo cifrado. Esta é a função central do ataque.
4. Busca de arquivos dentro da pasta-alvo, para que a execução alcance todos os arquivos do diretório.
5. Mensagem de resgate com instruções de pagamento.
6. Bloco de execução (`main`), que garante a ordem correta das funções.

![Arquivo do script criado na pasta Malware](images/08-criacao-ramsomware-py.png)

*Criação do arquivo do script na pasta de testes.*

**Execução.** Ao rodar o script no terminal, os arquivos de `teste_files` ficaram com conteúdo ilegível, o que confirma o efeito de ransomware.

![Execução do ransomware no terminal (exemplo do curso)](images/09-curso-execucao-ransomware.png)

*Exemplo do curso: mensagem de execução e arquivo já criptografado.*

**Descriptografia.** Criei um segundo script que carrega a chave salva e reverte a criptografia. Ele foi cuidadoso para não tentar descriptografar o próprio script nem o arquivo da chave. Ao executá-lo, os arquivos voltaram ao conteúdo original.

![Árvore de arquivos com chave.key e descriptografar.py (exemplo do curso)](images/10-curso-arquivos-chave-descriptografar.png)

*Exemplo do curso: a chave `chave.key` e o script de descriptografia lado a lado com os arquivos de teste.*

**Ponto de atenção.** As notas do curso destacam que, na prática, muitas vítimas pagam o resgate e nunca recebem a chave. Ou seja, pagar não é garantia de recuperação.

## 5. Parte 2: Keylogger simulado

**Biblioteca.** Usei `pynput` para monitorar as teclas pressionadas, executado pelo terminal.

![Pasta KEYLOGGER no VS Code](images/11-pasta-keylogger-vscode.png)

*Minha pasta do segundo exercício.*

![Instalação do pynput no terminal (exemplo do curso)](images/12-curso-pip-pynput.png)

*Exemplo do curso: instalação da biblioteca `pynput` com `pip`.*

**Construção.** O script tem três elementos principais:

1. Um filtro para ignorar teclas que não devem entrar no log.
2. Uma função que é chamada a cada tecla pressionada e grava o resultado em `log.txt`.
3. Um ouvinte de teclado que continua ativo até ser interrompido manualmente.

Antes de escrever o código, descrevi em um arquivo separado o comportamento esperado, para deixar claro o que o script deveria fazer.

![Notas com o comportamento esperado do keylogger](images/13-notas-funcionamento-keylogger.png)

*Minhas notas com o comportamento esperado, escritas antes do código.*

**Validação.** Com o script rodando, tudo o que digitei foi gravado em `log.txt`. O mesmo ocorreu com pesquisas na internet e com textos digitados em outros programas, como o Word, e em mensagens enviadas pela internet. Ou seja, o keylogger captura qualquer entrada de teclado, não só a de um campo específico.

![Execução do keylogger no terminal](images/14-execucao-keylogger.png)

*Execução do script no terminal.*

**Furtividade.** Mudei a extensão do script de `.py` para `.pyw`. No Windows, isso faz o Python rodar sem janela visível, em segundo plano. O comportamento é o mesmo do log, mas sem nenhum sinal visual. Esse é um dos comportamentos mais comuns em malware real.

**Envio remoto dos dados (simulado).** Para entender a etapa de exfiltração, automatizei o envio do log para uma conta de e-mail de teste. A conta exige MFA, o que impede o acesso só com login e senha, e por isso o envio precisou ser configurado de forma específica. O envio foi programado para acontecer a cada 60 segundos.

**Ponto de atenção.** Essa etapa mostra por que a defesa não pode depender só de antivírus. Mesmo sem acesso direto ao computador da vítima, os dados já capturados continuam saindo.

## 6. Defesa e prevenção

Conforme as notas, as medidas que mais se aplicam aos comportamentos observados no laboratório são:

- **Antivírus com detecção comportamental.** Os mais básicos já monitoram atividades suspeitas de aplicativos, não apenas assinaturas conhecidas. No laboratório, um script que criptografa vários arquivos em sequência ou captura teclas em segundo plano seria um alvo típico dessa detecção.
- **Firewall, de sistema e de rede.** Ajuda a bloquear conexões de saída não autorizadas, como o envio de dados para um servidor de e-mail desconhecido.
- **Comportamento do usuário.** Não clicar em links estranhos e não baixar programas desconhecidos. É a principal barreira contra engenharia social.
- **MFA em contas de e-mail.** Impede que o acesso seja feito só com a senha, como o próprio laboratório demonstrou.
- **Backups offline.** Não está nas notas do curso, mas é a medida que mais reduz o impacto de ransomware: sem a chave, o backup separado é a única forma de recuperação sem pagar o resgate. Incluí aqui por ser a recomendação padrão da área.

## 7. Relação entre teoria e prática

| Conceito estudado | Onde apareceu na prática | Evidência |
|---|---|---|
| Malware causa dano ou espionagem | Ransomware e keylogger implementados como exercício | Notas do desafio e exemplos do curso (imagens 01 a 03) |
| Criptografia simétrica e chave | Geração, salvamento e uso da chave para cifrar e decifrar | Arquivo de teste antes da execução (imagem 07); execução e árvore com `chave.key` do curso (imagens 09 e 10) |
| Engenharia social como porta de entrada | Explicado como vetor principal; reforça a importância da conscientização | Exemplo do curso (imagem 03) e notas do desafio |
| Keylogger e captura de entrada | Registro de teclas em `log.txt`, inclusive em pesquisas e editores | Execução do script (imagem 14) e notas do desafio |
| Furtividade (execução em segundo plano) | Extensão `.pyw` | Notas do desafio |
| Exfiltração de dados | Envio automático do log para conta de teste com MFA | Notas do desafio |
| Defesa em camadas | Antivírus comportamental, firewall, cuidado do usuário, MFA | Seção 6 |

## 8. O que não está neste repositório

- **Código-fonte dos scripts.** Optei por não publicar os código do ransomware nem do keylogger, mesmo sendo exercício de estudo, porque são programas de malware funcionais. O que documento aqui é o comportamento observado e o raciocínio por trás de cada etapa.
- **Capturas de tela com código.** Pelo mesmo motivo, as imagens que mostram código-fonte ficaram de fora, inclusive as do material do curso.
- **Capturas dos passos de ocultação e envio.** As imagens de saída do log do keylogger, do comando de renomeação para `.pyw` e da instalação da biblioteca de envio de e-mail também ficaram de fora. Elas mostram as etapas de ocultação e exfiltração, e o texto descreve essas etapas no nível que basta para o entendimento.

## 9. Reflexão

O ponto que mais chamou atenção foi perceber como são simples os blocos de construção de um malware. O que torna um ataque grave não é a complexidade técnica, mas a combinação de fatores: entrada pelo usuário, execução sem sinais visíveis e saída de dados por canais comuns como e-mail. A defesa eficaz também é em camadas, e nenhuma medida isolada basta.

Também fica claro que backup e cuidado no clique são mais importantes do que se imagina. Muita gente trata segurança como um problema só de software, mas boa parte do risco começa com uma decisão do próprio usuário.
