# ANOTAÇÕES DE AULA

- Em um primeiro momento, desenvolver pensando no endereçamento direto e somente depois se preocupar com o indireto, imediato, _flags_, etc.
- O programa só deverá ser carregado depois que a pilha for executada.
- Colocar na memória o programa que for executar, depois de iniciar a pilha (reservar o espaço necessário de acordo com o tamanho máximo).
- Pilha deve ser de tamanho 5 (5 palavras de 16 _bits_).
- Quando estiver rodando subrotina, salva as informações dos registradores na pilha (_push_) porque a subrotina vai usar os registradores. Quando finalizar, da um _pop_ na pilha e volta os valores dos registradores como estavam antes.
- Não precisamos nos preocupar com o tópico de interrupção.
- Não precisa entrada e saída no programa.
- Converter pra binário somente dentro do código para podermos entender o modo de endereçamento.
- Acumulador _MOP_ salva o modo de operação da execução (modo contínuo, modo contínuo interagindo com a interface ou modo de depuração).
- Nas chamadas de subrotina (comando _CALL_) a única informação salva em registrador será o _PC_ onde a pilha para isto não precisa ser maior que 5 palavras.
- end direto - recebe o endereço onde está o valor.
- end indireto - recebe o endereco e, dentro desse, tem outro endereço onde está o valor.
- imediato - o valor recebido como operando é o que deve ser utilizado.