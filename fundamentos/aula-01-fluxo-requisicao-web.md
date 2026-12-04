# Aula 01 — O caminho de uma requisição web

**Data:** 01/12/2026
**Módulo:** Fundamentos

## 🎯 Objetivo
Entender o que acontece quando eu digito https://www.google.com e aperta enter.
## 🛠️ O que eu fiz

### Exercício prático (DevTools + terminal)
abrir o navegador brave, apertei F12 → aba rede e acessei o google.com
### Resultados que encontrei 
- **Status code:** 200 OK
- **Porta usada:** :443
- **IP remoto (DevTools):** 2800:3f0:4004:813::200e curioso que no DevTools forneceu em ipv6
- **IP retornado pelo nslookup:** 2800:3f0:4004:80f::200e no nslookup apareceu ambos ipv6 e ipv4
- **Ping:**  Pacotes: Enviados = 4, Recebidos = 4, Perdidos = 0 (0% de
             perda)

## 🧠 O que eu entendi (com minhas palavras)
Tudo começa pelo DNS, que traduz a URL em um número IP
TCP faz o meio de campo o aperto de mão, posso conectar ao servidor?, servidor responder: pode, cliente da ok
HTTPS realiza a troca de certificados
Navegador responde com o os headers
Servidor responde com os status
Renderização

## 🔎 Teste rápido
1. **Se o DNS falhar, o site abre?**
   R: Se o DNS falhar o site não abre, pois o resolvedor não consegue consultar o domínio e consequentemente devolver o IP.

2. **Diferença HTTP vs HTTPS (e portas):**
   R: HTTP - porta 80 não utiliza criptografia vs HTTPS - porta 443 utiliza criptografia TLS por trás do HTTPS

3. **Duas aplicações no mesmo IP e mesma porta?**
   R: Quando uma aplicação está na porta 80 e eu tento abrir outra aplicação na mesma porta, o sistema da erro, pois a porta já está em uso.

4. **TCP handshake vem antes ou depois do DNS? E do TLS?**
   R: TCP handshake vem depois do DNS, e antes do TLS. 

## 📌 O que preciso revisar
O que é um "socket"
Aprender mais sobre ordem DNS - TCP - TLS - HTTP.
