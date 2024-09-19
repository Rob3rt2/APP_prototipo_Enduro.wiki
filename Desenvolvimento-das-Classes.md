## RESPONSÁVEIS PELO DESENVOLVIMENTO
Gabriele Batista Sousa e Yuri Telis Garcia

## DESENVOLVIMENTO
Como parte inicial do desenvolvimento das classes, foi elaborado um documento com as atualizações a serem feitas no projeto que inicialmente eram:
- Implementação da navegação via BottomNavigationBar, que não foi adicionada antes por dificuldades.
- Adição de uma nova página falando sobre os jogos que possuem uma temática similar a de Enduro que irá conter um carrossel de informações que contém: título do jogo, capa do jogo, descrição (como é o jogo), desenvolvedora, console, modo de jogo e gênero. Este carrossel poderá ser controlado manualmente pelo usuário, mudando para o próximo ou para o anterior, ou automaticamente, passando para o próximo depois de um determinado tempo.
- A página sobre o jogo será alterada, tendo informações sobre como o jogo funciona, a desenvolvedora do jogo e o console onde é possível jogá-lo e tirando informações que passarão a ser do carrossel de eventos.
- Implementação de um carrossel de imagens para os eventos que ocorrem no jogo com uma descrição para cada um, onde o usuário irá conseguir mexer manualmente ou deixar o carrossel ir passando as informações automaticamente. <br>
E juntamente disso, foi elaborado o seguinte diagrama de classes:
![diagrama de classes pdm drawio](https://github.com/user-attachments/assets/5249078f-b300-4e21-9797-35d1c3e82913) <br>
Onde cada classe vai funcionar do seguinte modo: <br>
A classe Evento guarda os eventos que ocorrem no jogo com seu nome, uma imagem do evento e sua descrição, ela teria a funcionalidade de um carrossel contando com métodos para avançar, voltar e mudar automaticamente o index. No entanto, a responsável por implementar esta classe desistiu de implementar por dificuldades, sequer pediu ajuda sobre como fazer o carrossel. <br>
A classe Enduro