Atividade 1.

1.
HTTP (Hypertext Transfer Protocol) – Responsável pela comunicação entre clientes (navegadores) e servidores.

HTTPS (HTTP Secure) – Versão segura do HTTP, utilizando criptografia TLS/SSL.

FTP (File Transfer Protocol) – Usado para transferência de arquivos entre clientes e servidores.

SFTP (Secure File Transfer Protocol) – Versão segura do FTP, baseada em SSH.

2.
O cliente faz uma requisição ao servidor. O servidor recebe e processa os dados. Aí ele gera uma resposta e manda para o cliente. O cliente recebe e exibe na tela.

3.
O HTTP é tipo uma ponte entre o cliente e o servidor. Permitindo os dois interagirem.

4.
a)GET, POST, DELETE

b)200 OK- Padrão de resposta quando se obtém sucesso, 404 not found- quando A página não foi encontrada, 504 bad gateway- Site fora do ar, manutenção, ou não existe.

5.

Para que informações chegue sem que o cliente precise fazer uma nova requisição, pode ser utilizado:

WebSockets- Que permite uma conexão bidirecional entre servidor e cliente. Isso faz com que seja possível receber e enviar informações em tempo real.

Long Polling- O cliente faz uma nova requisição, e a conexão do servidor continua aberta até até ter uma informação nova à enviar. Quando o servidor responde, o cliente faz uma outra requisição imediatamente.

SSE (Server sent events)- O servidor fica enviando dados sem parar por uma conexão HTTP aberta, mas o cliente não pode enviar nenhum dado de volta.