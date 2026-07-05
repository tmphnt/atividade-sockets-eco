# Relatório — Atividade Prática: Sockets TCP

**Disciplina:** Sistemas Distribuídos
**Dupla:** Tom Pereira Hunt, Pedro Henrique Gimenez
**Data:** 05/07/2026

---

## Nível 1 — Inspecionar o código

### 1.1 Servidor (`servidor.py`)

Descreva com suas palavras o que cada chamada abaixo faz e por que ela
é necessária:

| Chamada | O que ela faz? |
|---------|---------------|
| `socket.socket(AF_INET, SOCK_STREAM)` | Cria o socket, que é o ponto de comunicação que o SO dá pro programa. AF_INET = IPv4 e SOCK_STREAM = TCP (conexão confiável, orientada a fluxo de bytes). |
| `servidor_socket.bind((HOST, PORTA))` | Amarra o socket num endereço e porta da máquina (aqui 0.0.0.0:5000). Sem o bind o SO não sabe em qual porta entregar as conexões que chegam pra esse processo. |
| `servidor_socket.listen(5)` | Põe o socket em modo de escuta (passivo) e cria a fila de conexões pendentes. O 5 é o backlog, quantas conexões podem ficar esperando na fila antes de serem aceitas. |
| `servidor_socket.accept()` | Trava esperando um cliente conectar. Quando conecta devolve um socket novo (o `conn`) só pra aquela conversa, mais o endereço do cliente. O socket original continua escutando pros próximos. |
| `conn.recv(TAMANHO_BUFFER)` | Lê o que o cliente mandou, até 1024 bytes por vez. Devolve os bytes (e trava até chegar algo, ou volta vazio se o cliente fechou a conexão). |
| `conn.sendall(resposta.encode("utf-8"))` | Manda a resposta de volta pro cliente. Tem que codificar a string pra bytes (utf-8) antes, porque o socket trabalha com bytes e não com texto. |
| `conn.close()` | Fecha a conexão com aquele cliente e libera o socket conn. O servidor volta pro accept esperando o próximo. |

### 1.2 Cliente (`cliente.py`)

| Chamada | O que ela faz? |
|---------|---------------|
| `socket.socket(AF_INET, SOCK_STREAM)` | Cria o socket TCP/IPv4 do lado do cliente, igual o do servidor. É por ele que o cliente fala com o servidor. |
| `cliente_socket.connect((HOST_SERVIDOR, PORTA_SERVIDOR))` | Começa o handshake do TCP e conecta no servidor no host/porta. O host "servidor" é resolvido pro IP do container pelo DNS interno do Docker. |
| `cliente_socket.sendall(mensagem.encode("utf-8"))` | Manda a mensagem pro servidor em bytes utf-8. Usamos sendall pra garantir que vai tudo de uma vez. |
| `cliente_socket.recv(TAMANHO_BUFFER)` | Espera e lê a resposta (o eco) que o servidor devolveu, até 1024 bytes. |

### 1.3 Rede e contêineres

Por que o cliente usa o hostname `"servidor"` em vez de `"localhost"`
para se conectar? O que aconteceria se usasse `"localhost"`?

> _Resposta:_ Porque cada container é isolado e tem o próprio localhost (o
> loopback aponta pra ele mesmo). Se o cliente usasse localhost ele ia tentar
> conectar nele mesmo, na porta 5000 do container do cliente, onde não tem
> ninguém escutando, ia dar connection refused. O "servidor" é o hostname do
> serviço na rede rede-eco e o DNS interno do Docker resolve esse nome pro IP
> do container do servidor. Por isso a gente usa o nome do serviço e não
> localhost.

---

## Nível 2 — Modificar o servidor

Descreva as mudanças que você fez no `servidor.py` para:

1. Devolver a mensagem **em maiúsculas**:

   > _O que foi alterado e por quê:_ Trocamos a linha `resposta = mensagem` por
   > `resposta = mensagem.upper()`. Antes o servidor só copiava a mensagem de
   > volta (eco exato), agora ele passa tudo pra maiúscula antes de mandar. O
   > resto do fluxo (encode + sendall) ficou igual, porque a única coisa que
   > muda é o conteúdo da variável resposta.

2. Exibir no log o **contador de mensagens recebidas** acumulado:

   > _O que foi alterado e por quê:_ A variável global total_mensagens = 0 já
   > existia. Botamos total_mensagens += 1 dentro do if dados: (assim só conta
   > quando chega mensagem de verdade) e jogamos o valor no log,
   > Mensagem #{total_mensagens} recebida. Como o incremento acontece dentro da
   > função, tivemos que deixar o global total_mensagens no começo dela, senão o
   > Python cria uma variável local e o contador zera a cada conexão.

Após a modificação, você precisou rodar `docker compose up --build`.
Por que o `--build` é necessário aqui?

> _Resposta:_ Porque o servidor.py é copiado pra DENTRO da imagem no
> `COPY servidor.py .` do Dockerfile, na hora do build. Se a gente rodar só
> `docker compose up` sem o --build ele reaproveita a imagem antiga que já
> estava construída, com o código velho, e a nossa alteração não aparece. O
> --build força reconstruir a imagem pegando o servidor.py atualizado.

---

## Observações livres

Anote aqui qualquer comportamento inesperado que observaram, erros que
apareceram e como resolveram, ou dúvidas que ainda têm:

> - Os logs do servidor e do cliente aparecem misturados no terminal, igual o
>   README avisou. Faz sentido, são dois processos rodando em paralelo em
>   containers diferentes, cada um imprimindo no seu tempo.
> - O contador só chega em #1 numa execução normal, porque o cliente manda uma
>   mensagem só e já fecha. Pra ver #2, #3... dá pra subir o cliente de novo
>   (docker compose up sem derrubar o servidor) que o número continua de onde
>   parou, porque o servidor fica no ar no while True.
> - Testamos tirar o depends_on do docker-compose.yml como o README sugeriu. Umas
>   vezes o cliente subiu mais rápido que o servidor e tomou connection refused
>   no connect, porque tentou conectar antes do servidor estar no listen. Com o
>   depends_on de volta parou de acontecer.

---

## Dúvida para a próxima aula

Escreva **uma pergunta** que surgiu durante a atividade e que vocês
gostariam de ver respondida na aula seguinte:

> Do jeito que tá, o servidor atende um cliente por vez (é single-thread e
> trata a conexão inteira dentro do while). Como faria pra ele atender vários
> clientes ao mesmo tempo sem um travar o outro? Thread por conexão,
> select/asyncio, outra coisa? E qual que é mais usada na prática?
