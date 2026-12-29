# Wikipedia Reader 📚

Um aplicativo desenvolvido com **Flutter** que busca e exibe resumos aleatórios de artigos da Wikipédia. O usuário pode ler o conteúdo de um artigo e solicitar outro tocando no botão **Next random article**.

Este projeto faz parte dos estudos da trilha oficial de aprendizado do Flutter e introduz o trabalho com dados externos, requisições HTTP e gerenciamento de estado.

## 🎯 Objetivo do projeto

Aprender a buscar informações de uma API, converter uma resposta JSON em objetos Dart e atualizar a interface quando os dados recebidos mudam.

## ✨ Funcionalidades

- Busca um artigo aleatório na Wikipédia em português.
- Exibe o título e o resumo do artigo.
- Mostra a descrição e a imagem quando esses dados estão disponíveis.
- Permite buscar outro artigo pelo botão **Next random article**.
- Exibe um indicador enquanto a requisição está em andamento.
- Apresenta uma mensagem quando ocorre um erro HTTP tratado pelo aplicativo.

## 🧠 Conceitos praticados

- **Requisições HTTP:** comunicação com uma API REST usando o pacote `http`.
- **Programação assíncrona:** uso de `Future`, `async` e `await` para aguardar respostas da internet.
- **JSON:** conversão da resposta com `jsonDecode()`.
- **Model:** representação dos dados da Wikipédia em classes Dart, como `Summary`, `TitlesSet` e `ImageFile`.
- **Tratamento de erros:** verificação do código de resposta HTTP e tratamento de `HttpException`.
- **MVVM:** separação entre a interface (`ArticleView`), o gerenciamento de estado (`ArticleViewModel`) e o acesso aos dados (`ArticleModel`).
- **ChangeNotifier:** notificação de mudanças no estado por meio de `notifyListeners()`.
- **ListenableBuilder:** reconstrução da parte da interface que observa o ViewModel.
- **Widgets reutilizáveis:** separação da apresentação do conteúdo em componentes como `ArticlePage` e `ArticleWidget`.

## 🔄 Fluxo de funcionamento

1. A tela inicial cria o `ArticleModel` e o `ArticleViewModel`.
2. O `ArticleViewModel` inicia a busca de um artigo e informa que está carregando.
3. O `ArticleModel` faz uma requisição para a API de resumos aleatórios da Wikipédia.
4. A resposta JSON é convertida em um objeto `Summary`.
5. O ViewModel armazena o artigo recebido — ou o erro, caso a requisição falhe — e notifica os observadores.
6. O `ListenableBuilder` atualiza a interface para mostrar o carregamento, o erro ou o artigo.
7. Ao tocar em **Next random article**, o processo de busca começa novamente.

## 🛠️ Tecnologias e pacotes

- [Flutter](https://flutter.dev/)
- [Dart](https://dart.dev/)
- [`http`](https://pub.dev/packages/http) — requisições HTTP.
- [`material_ui`](https://pub.dev/packages/material_ui) — componentes de interface utilizados no projeto.
- [Wikipedia REST API](https://en.wikipedia.org/api/rest_v1/) — fonte dos resumos dos artigos.

> A implementação deste projeto utiliza o domínio `pt.wikipedia.org`, portanto busca conteúdo da Wikipédia em português.

## ▶️ Como executar

Certifique-se de ter o Flutter instalado e configurado. Na pasta do projeto, execute:

```bash
flutter pub get
flutter run
```

Para executar no Chrome, caso o projeto esteja configurado para web:

```bash
flutter run -d chrome
```

É necessário ter conexão com a internet para carregar os artigos e suas imagens. A implementação apresentada neste repositório trata respostas HTTP cujo código de status não seja `200`; outras falhas de conexão também podem precisar de tratamento adicional.

## 📚 Referência

Projeto desenvolvido acompanhando a seção de gerenciamento de estado da trilha oficial de aprendizado do Flutter:

- [Set up your project](https://docs.flutter.dev/learn/pathway/tutorial/set-up-state-project)
- [Make HTTP requests](https://docs.flutter.dev/learn/pathway/tutorial/http-requests)
- [Use ChangeNotifier to update app state](https://docs.flutter.dev/learn/pathway/tutorial/change-notifier)
- [Use ListenableBuilder to update app UI](https://docs.flutter.dev/learn/pathway/tutorial/listenable-builder)

---

Projeto educacional desenvolvido para praticar Flutter, Dart, consumo de APIs e gerenciamento de estado.
