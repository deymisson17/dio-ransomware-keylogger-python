# Desafio de Projeto DIO: Simulando Ransomware e Keylogger com Python

> **Aviso Educacional:** Todo o conteúdo deste repositório faz parte de um estudo prático do curso básico de Cibersegurança da DIO, executado exclusivamente em ambiente controlado e para fins de aprendizado. O objetivo é entender como essas ameaças funcionam por dentro para aprender a se defender delas.

---

## Sobre o Desafio

Este repositório documenta minha participação no desafio de projeto "Simulando um Malware de Captura de Dados Simples em Python e Aprendendo a se Proteger", do curso de Cibersegurança da [DIO (Digital Innovation One)](https://www.dio.me/), ministrado pela professora **Isadora Ferrão**. O desafio propõe duas abordagens possíveis: implementar os exemplos de Ransomware e Keylogger apresentados nas aulas, ou documentar em detalhes o estudo, a análise e a reflexão sobre o funcionamento dessas ameaças. Optei pela segunda abordagem, focando em entendimento técnico e consciência de segurança, sem publicar código funcional de malware.

## Estrutura do Repositório

Como optei por documentar em vez de reimplementar os scripts, este repositório contém apenas este README com a análise completa do desafio. Os arquivos originais de estudo (`ransoware.py`, `descriptografar.py`, `keylogger.pyw`, `keylogger_email.py`, entre outros) fazem parte do material de aula da DIO e não foram incluídos aqui propositalmente, para evitar a distribuição de código de captura/sequestro de dados funcional.

---

## Minhas Primeiras Impressões

Isso mudou bastante minha visão sobre segurança digital. Percebi que vulnerabilidades muitas vezes não acontecem só por falhas avançadas no sistema, mas pela execução descuidada de arquivos desconhecidos e pela falta de práticas básicas de proteção.

---

## O Que Eu Aprendi com as Aulas e os Arquivos do Desafio

Nas aulas ministradas pela professora Isadora Ferrão, o conteúdo foi apresentado de forma bem prática: cada conceito teórico de ameaça vinha acompanhado de um exemplo de código correspondente, o que ajudou bastante a conectar a teoria (como a ameaça funciona) com a prática (como ela é implementada). A seguir, o que ficou mais claro para mim em cada exemplo.

### 1. Ransomware Simulado

* Entendi, de um jeito bem simples, que um ransomware funciona basicamente assim: o programa "tranca" os arquivos da vítima usando uma espécie de código secreto (a chave de criptografia), deixando tudo ilegível até que essa chave seja usada de volta para destrancar.
* O que mais me chamou atenção é que o próprio script tem o cuidado de não se autodestruir nem apagar a chave sem querer — porque, se isso acontecesse, nem o próprio atacante conseguiria desfazer o "sequestro".
* O arquivo com a "nota de resgate" mostra a parte psicológica do golpe: uma mensagem de urgência pedindo pagamento, parecida com as que aparecem em ataques reais.
* Ficou bem claro por que a chave é tão importante: sem ela, não tem como recuperar os arquivos. Na vida real, o criminoso não deixa essa chave disponível na máquina da vítima — por isso ter backup é essencial, já que ele te permite recuperar os arquivos sem depender do atacante.

### 2. Keylogger Simulado

* Aprendi que um keylogger é um programa que fica "escutando" tudo que é digitado no teclado, em segundo plano, sem o usuário perceber, e salva isso em um arquivo de texto.
* Olhando o resultado dessa captura, dá pra entender o perigo: qualquer senha ou informação digitada fica registrada ali, exatamente como foi digitada.
* Também vi uma versão mais avançada, que em vez de só salvar num arquivo no computador, envia o que foi capturado por e-mail de tempos em tempos. Isso me ajudou a entender por que esse tipo de ataque é tão difícil de perceber: ele tenta ser o mais discreto possível.
* **Lição extra sobre credenciais:** no material de estudo, o e-mail e a senha usados para esse envio automático estavam escritos direto no código, como exemplo didático. Isso me ensinou que, antes de publicar qualquer projeto no GitHub, é essencial remover senhas, chaves e dados sensíveis de teste.

---

## Por Que a Cibersegurança é Tão Importante?

Depois de ver esses códigos funcionando, fica evidente que a cibersegurança não é apenas "coisa de grande empresa". Qualquer pessoa que usa computador ou celular está exposta se não tiver atenção.

Um único arquivo baixado de fonte duvidosa pode:

* **Sequestrar documentos e fotos importantes** em segundos (Ransomware);
* **Roubar senhas de banco, e-mails e redes sociais** sem mostrar nenhuma janela na tela (Keylogger).

---

## Reflexão sobre Defesa e Prevenção

A parte mais valiosa do desafio foi pensar em como evitar esse tipo de ataque no dia a dia:

* **Conscientização do Usuário:** A maior porta de entrada ainda é o erro humano (phishing, anexos falsos e downloads piratas). Desconfiar antes de clicar continua sendo a primeira barreira.
* **Antivírus e EDR:** Servem para detectar comportamentos suspeitos, como um script desconhecido alterando vários arquivos de uma vez ou capturando o teclado em segundo plano.
* **Firewall e Monitoramento de Rede:** Ajudam a bloquear conexões de saída não autorizadas, impedindo que scripts enviem dados capturados para servidores externos (como o envio SMTP periódico do `keylogger_email.py`).
* **Sandboxing:** Testar arquivos suspeitos em um ambiente isolado (como uma máquina virtual ou sandbox) evita que eles atinjam o sistema principal.
* **Backups Frequentes e MFA:** Manter cópias de segurança desconectadas protege contra ransomware, e a autenticação em dois fatores (MFA) ajuda a proteger contas mesmo que uma senha seja vazada por um keylogger.

---

## Observação de Segurança para o Repositório

Os dados sensíveis de teste (como credenciais de e-mail e chaves de criptografia usadas nos exemplos da aula) devem ser substituídos por valores genéricos ou ignorados antes de compartilhar qualquer repositório publicamente. Por esse mesmo motivo, optei por não incluir os scripts originais neste repositório — apenas a análise e a documentação do aprendizado.

---

## Conclusão

Este projeto foi um ótimo passo inicial nos meus estudos em cibersegurança na DIO. As aulas da professora Isadora Ferrão foram essenciais para tornar esse aprendizado acessível, mostrando que entender como um ataque simples é construído torna muito mais fácil enxergar por que cada medida de proteção existe e como aplicá-la melhor na prática.
