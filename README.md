# 🛡️ Estudo sobre Ameaças Cibernéticas e Estratégias de Defesa
Projeto desenvolvido para o **Bootcamp Santander Cibersegurança do Zero à Prática** da [DIO](https://dio.me), com foco 100% educacional em compreender o funcionamento teórico de ameaças digitais e, principalmente, como preveni-las e mitigá-las.
---
## 🎯 Objetivos
- Entender conceitualmente como funcionam **Ransomware** e **Keyloggers**.
- Identificar as principais brechas humanas e técnicas exploradas por essas ameaças.
- Documentar medidas práticas de proteção, detecção e resposta.
---
## 🔒 1. O que é Ransomware?
O *Ransomware* é um tipo de software malicioso que bloqueia o acesso ao sistema ou criptografa arquivos da vítima, exigindo um pagamento ("resgate") para devolver o acesso.
- **Principais portas de entrada:** anexos maliciosos em e-mails (*phishing*), downloads de fontes não confiáveis e vulnerabilidades em sistemas desatualizados.
- **Impacto:** perda de disponibilidade dos dados, paralisação de serviços e risco de vazamento de informações.
- **Minhas anotações da aula:**
  > `[Escreva aqui, com suas palavras, o que mais chamou sua atenção sobre como o ransomware age nos arquivos]`
---
## ⌨️ 2. O que é Keylogger?
O *Keylogger* é uma ameaça focada em espionagem: ele registra as teclas digitadas pelo usuário para tentar capturar senhas, dados bancários e informações confidenciais.
- **Principais riscos:** roubo de credenciais, invasão de contas e acesso indevido a sistemas corporativos ou pessoais.
- **Sinais de alerta:** processos desconhecidos rodando em segundo plano, lentidão incomum ou conexões de saída suspeitas.
- **Minhas anotações da aula:**
  > `[Escreva aqui o que você entendeu sobre os riscos do keylogger e por que ele depende de discrição]`
---
## 🛡️ 3. Medidas de Defesa e Mitigação
| Camada de Proteção | Como ajuda a defender |
|---|---|
| **Antivírus / EDR** | Detecta comportamentos suspeitos (como criptografia em massa ou captura de teclas) e bloqueia execuções maliciosas. |
| **Firewall** | Controla o tráfego de rede e impede conexões de saída não autorizadas usadas para enviar dados capturados. |
| **Sandboxing** | Isola programas desconhecidos em um ambiente seguro de testes, evitando que afetem o sistema principal. |
| **Backups (Regra 3-2-1)** | Garante cópias seguras (incluindo uma offline/isolada) para recuperar arquivos sem ceder a resgates. |
| **MFA (Autenticação em Dois Fatores)** | Mesmo que uma senha seja capturada, dificulta o acesso à conta por exigir um segundo fator de confirmação. |
| **Conscientização do Usuário** | Reduz cliques em links suspeitos, anexos desconhecidos e golpes de engenharia social. |