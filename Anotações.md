# ANOTAÇÕES DE AULA

- realizar primeiro endereçamento direto e dps implementar indireto
- programa só pode ser carregado dps da pilha ser executada
- colocar na memória o programa q for executar, depois de iniciar a pilha (reservar o espaço necessário de acordo com o tamanho máximo)
- pilha de tamanho 100, 100 palavras de 16 bits, que seria nosso tipo lá “short” do Java
- quando estiver rodando subroutine, salva as informações dos registradores na pilha (push) por que a subroutine vai usar os registradores, aí quando finalizar da um pop na pilha e volta os valores dos registradores como tava antes
- não precisa interrupção
- não precisa entrada e saída
- converter pra binario dentro do código para saber o modo de endereçamento
- inicial pode fazer sem flags e fazer com endereçamento direto, depois pensamos no indireto, imediato etc
- acumulador MOP (acumulador enchedor de linguiça) salva o modo de operação da execução. Modo contínuo, modo contínuo interagindo com a interface ou modo de depuração
- nas chamadas de subrotina (comando CALL) a única informação salva em registrados será o PC onde a pilha para isto não precisa ser maior que 5 palavras
- end direto - recebe o endereço onde está o valor 
- end indireto - recebe o endereco e dentro desse endereço tem outro endereço da onde está o valor 
- imediato - o valor recebido como operando é o que deve ser utilizado