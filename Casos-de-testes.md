Casos de testes
# Caso 1: 
->	Itens necessários: 

3 Computadores. 1 proxy, 1 servidor, 1 cliente.

->	Ordem dos eventos:

1.	Iniciar cliente
2.	Iniciar proxy
3.	Iniciar servidor.
4.	Desligar servidor
5.	Ligar servidor
6.	Desligar proxy
7.	Ligar Proxy

# Caso 2: 

Itens necessários: 

4 Computadores. 1 proxy, 2 servidores com capacidade de 5 requisição, 3 clientes(no mesmo computador).

->	Ordem dos eventos:

1.	Iniciar servidor¹
2.	Iniciar Proxy
3.	Iniciar cliente¹ e cliente² simultaneamente 
4.	Iniciar servidor²
5.	Iniciar cliente³
6.	Parar servidor¹
7.	Parar cliente³

# Caso 3: 

Itens necessários: 

3 Computadores. 1 proxy, 1 servidor com serviço do detran A¹ e serviço Detran B², 2 clientes alternando requisições do serviço A e B.

->	Ordem dos eventos:

1.	Iniciar proxy
2.	Iniciar servidor¹
3.	Iniciar servidor ²
4.	Iniciar cliente¹
5.	Iniciar cliente²
6.	Encerrar servidor¹
7.	Iniciar servidor¹
