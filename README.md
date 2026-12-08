# Simulador_Campeonato — JavaFX

Projeto de campeonato de futebol com Java 21 e JavaFX 21.

## Executar
Na pasta raiz do projeto, execute:

```bash
mvn clean javafx:run
```

Também é possível executar a classe `org.example.App` pelo IntelliJ, desde que as dependências JavaFX do projeto tenham sido importadas.

## Interface
- Menu inicial e configuração centralizados.
- Chaveamento em formato de árvore, com confrontos espelhados e decisão no centro.
- Médias ATA, MEI e DEF apresentadas abaixo da identificação do time.
- Escalação 4-3-3 organizada em quatro colunas no campo.
- Tela de partida com placar, siglas, minutagem e narração em destaque.
- Cada mensagem da narração permanece na tela por aproximadamente dois segundos.
- Estilos visuais definidos em `resources/view/app.css`.

## Estrutura
- `app/`: regras de negócio, times, jogadores, fases, confrontos e resultados.
- `controller/`: controllers das telas JavaFX.
- `service/`: contexto compartilhado e navegação entre telas.
- `resources/view/`: arquivos FXML e folha de estilos CSS.
- `resources/images/`: imagem do campo.

## Validação desta versão
- Classes de domínio compiladas com OpenJDK 21.
- Cinco arquivos FXML validados como XML.
- A compilação integral e a execução visual JavaFX ainda precisam ser confirmadas em um ambiente com as dependências JavaFX disponíveis.
