# FlutterApp - Semana 9

Este repositório faz parte das atividades da disciplina **Desenvolvimento de Aplicativos 1**.  
Na **Semana 9**, foi criada a branch `semana9`.

## O que foi feito nesta semana
- Estudo sobre **leiautes e componentes visuais** no Flutter.  
- Implementação prática no arquivo **`lib/components.dart`**, criando diversos **widgets de interface**.  
- Cada componente foi testado e exibido na página **Componentes**, criada anteriormente na semana 8.

## Componentes e Leiautes estudados

### 1. **Card**
Componente com sombra e bordas arredondadas, usado para destacar informações.  
Foi criado um `Card` simples com texto de exemplo.

### 2. **Container**
Um dos widgets mais versáteis do Flutter.  
Permite definir:
- **Margem externa (`margin`)**
- **Preenchimento interno (`padding`)**
- **Borda (`border`)**
- **Cores e arredondamento (`decoration`)**

### 3. **ListView**
Exibe uma lista de elementos com rolagem.  
No exemplo, foi criado um `ListView` horizontal com vários `Containers` representando itens.

### 4. **GridView**
Exibe elementos em formato de **grade**.  
Foi usado o `GridView.count` com 3 colunas, criando uma pequena grade de cartões.

### 5. **Stack**
Permite **sobrepor** elementos.  
No exemplo, um `Container` colorido, um `Icon` e um `Text` foram posicionados sobrepostos.

### 6. **ConstrainedBox**
Define **limites mínimos e máximos** de tamanho para seu conteúdo.  
O exemplo mostra um espaço limitado a **250x100 pixels**, com texto centralizado.

### 7. **SingleChildScrollView**
Permite rolagem de um conteúdo único que excede o tamanho da tela.  
Foi usado para exibir uma coluna de 20 linhas de texto roláveis.

---

## Estrutura da Página
Todos os componentes foram adicionados dentro de:
- Um `Scaffold` com `AppBar` personalizada.
- Um `SingleChildScrollView` para rolagem vertical.
- Um `Column` contendo os componentes um abaixo do outro, separados por `SizedBox` para espaçamento.

---

## Branches do projeto
- **main** → Base inicial (semana 2)  
- **semana3** → Testes unitários (`dart_test.dart`)  
- **semana4** → Estruturas de dados **List** e **Map**  
- **semana5** → Orientação a Objetos no Dart  
- **semana6** → Programação assíncrona com `Future` e `Stream`  
- **semana7** → Interface inicial com contador e botões  
- **semana8** → Navegação entre páginas com `Navigator` e menu lateral (`Drawer`)  
- **semana9** → Criação e estudo de **componentes e leiautes** (`Card`, `Container`, `ListView`, `GridView`, `Stack`, `ConstrainedBox`, `SingleChildScrollView`)

---

✍️ Autor: [Adriano de Paula](https://github.com/adriano-de-paula)
