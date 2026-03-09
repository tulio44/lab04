# Reflexão — Roteiro 2

## 1. Síntese

Dos tipos de transparência do laboratório, o mais difícil de implementar corretamente parece ser a transparência de relocação. Na migração, o sistema precisa separar estado da instância, mas na relocação isso acontece enquanto o recurso ainda está em uso. Então não basta só persistir dados: também é preciso manter a comunicação funcionando e evitar perda ou desordem de mensagens.

## 2. Trade-offs

Um exemplo seria apps de streaming, jogos onlines ou lojas virtuais. Se o sistema esconder demais que depende de rede, o usuário pode achar que tudo funciona como chamada local, imediata e sem falhas. Quando algo trava, ele não entende se foi timeout, lentidão ou queda do serviço. Nesse caso, assumir que existe latência e possibilidade de erro deixa o sistema mais claro e mais resiliente.

## 3. Conexão com Labs anteriores

O `async/await` se conecta com isso porque deixa explícito que uma operação pode demorar e depender de I/O. Em sistemas distribuídos, isso é importante porque quebra a ilusão de chamada local simples. Na Tarefa 7, isso apareceu bem: usar `async` e um nome mais explícito ajuda a mostrar que existe rede, espera e possibilidade de falha. O código fica menos “mágico”, mas mais honesto.

## 4. GIL e multiprocessing

A Tarefa 6 usar `multiprocessing` fez mais sentido do que `threading`. O GIL do CPython impede que duas threads executem bytecode Python ao mesmo tempo no mesmo processo, o que pode atrapalhar a demonstração da race condition. Já com processos separados, a concorrência fica mais próxima de um sistema distribuído real. Assim, ficou mais fácil entender por que um `threading.Lock()` local não resolve e por que o lock distribuído com Redis resolve.

## 5. Desafio técnico

A principal dificuldade foi ajustar o ambiente e depois corrigir a tarefa de concorrência. No começo houve confusão com a `.venv`. Depois, na Tarefa 6, a primeira versão do lock não fazia um processo esperar o outro, então o resultado ainda saía errado. Quando isso foi corrigido com o lock do Redis, o saldo final ficou em R$500 e o objetivo da tarefa ficou bem claro.