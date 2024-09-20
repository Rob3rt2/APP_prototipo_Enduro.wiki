## RESPONSÁVEIS PELO DESENVOLVIMENTO
Gabriele Batista Sousa e Yuri Telis Garcia

## DIVISÃO DE TAREFAS
- Responsável pela implementação das classes Enduro e Eventos: Gabriele.
- Responsável pela implementação da classe JogoSimilar, por toda a documentação e todas as atualizações e revisões do aplicativo: Yuri.

## DESENVOLVIMENTO
Como parte inicial do desenvolvimento das classes, foi elaborado um documento com as atualizações a serem feitas no projeto que inicialmente eram:
- Implementação da navegação via BottomNavigationBar, que não foi adicionada antes por dificuldades.
- Adição de uma nova página falando sobre os jogos que possuem uma temática similar a de Enduro que irá conter um carrossel de informações que contém: título do jogo, capa do jogo, descrição (como é o jogo), desenvolvedora, console, modo de jogo e gênero. Este carrossel poderá ser controlado manualmente pelo usuário, mudando para o próximo ou para o anterior, ou automaticamente, passando para o próximo depois de um determinado tempo.
- A página sobre o jogo será alterada, tendo informações sobre como o jogo funciona, a desenvolvedora do jogo e o console onde é possível jogá-lo e tirando informações que passarão a ser do carrossel de eventos.
- Implementação de um carrossel de imagens para os eventos que ocorrem no jogo com uma descrição para cada um, onde o usuário irá conseguir mexer manualmente ou deixar o carrossel ir passando as informações automaticamente. <br>

E juntamente disso, foi elaborado o seguinte diagrama de classes:
![diagrama de classes pdm drawio](https://github.com/user-attachments/assets/5249078f-b300-4e21-9797-35d1c3e82913) <br>

Onde cada classe vai funcionar do seguinte modo: <br>
A classe Evento guarda os eventos que ocorrem no jogo com seu nome, uma imagem do evento e sua descrição, ela teria a funcionalidade de um carrossel contando com métodos para avançar, voltar e mudar automaticamente o index. A classe foi implementada na página de mesmo nome, no entanto, a responsável por implementar esta classe desistiu de implementar por dificuldades, sequer pediu ajuda sobre como fazer o carrossel. <br>

- Notas: Não foi possível implementar o carrocel pois não conseguia testar o app, porque mesmo tentando de várias formas não foi possível clonar o projeto corretamente, e mesmo pedindo ajuda para vário colegas incluse ao outro integrante não foi possível clonar o projeto, entao as alterações feitas foram as que não precisava testar o aplicativo.

A classe Enduro guarda as informações sobre o jogo, contando com o titulo, a imagem do jogo, uma descrição detalhada, a desenvolvedora e o console em que ele está presente. A classe foi implementada na página inicial do aplicativo substituindo informações antes presentes lá, no entanto foi necessário fazer alterações posteriores às da integrante responsável pela implementação desta classe por conta de erros cometidos por ela. <br>

Código antes das alterações:
![image](https://github.com/user-attachments/assets/165c1feb-fb7d-4ae8-8c2d-3d3ecd05d179)

Código depois das alterações:
![image](https://github.com/user-attachments/assets/ce1ac382-8dd5-48a0-86e5-ebd07efcdd5c)

A classe JogoSimilar guarda os jogos que tem a temática similar a de Enduro tendo a funcionalidade de um carrossel informativo contendo o titulo, uma imagem, uma breve descrição, a desenvolvedora, os consoles que o jogo roda, o modo de jogo e os gêneros em que o jogo se encaixa e conta com os métodos de avançar, voltar e mudar automaticamente o index. A classe foi implementada no arquivo de mesmo nome, as instâncias foram feitas na página JogoSimPag - com ligação ao arquivo onde a classe está - usando uma lista e os métodos avancar e voltar foram também implementados, porém por dificuldades técnicas o método "mudarAutoJogoSim" não foi implementado (apesar de várias tentativas). <br>

## GRAVAÇÃO DA TELA
<a href="https://drive.google.com/file/d/1m54GHjZj3N8yTNnjkuWFk32P5JO4Q5qR/view?usp=drive_link"> Link da gravação </a>