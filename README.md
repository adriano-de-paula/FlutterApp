# FlutterApp - Semana 11

Este repositório faz parte das atividades da disciplina **Desenvolvimento de Aplicativos 1**.  
Na **Semana 11**, foi criada a branch `semana11`.

## O que foi feito nesta semana
- Criação da nova branch **`semana11`**.
- Estudo e aplicação de **temas personalizados no Flutter**.  
- Criação de um arquivo separado chamado **`theme.dart`**, responsável por armazenar o esquema de cores do app.
- Alteração do arquivo **`main.dart`** para importar e aplicar o novo tema, permitindo o uso de **modo claro e modo escuro**.

---

## Conceitos aprendidos

### 🎨 **ThemeData**
O `ThemeData` define a aparência geral do aplicativo, controlando:
- Fontes  
- Cores  
- Ícones  
- Botões  
- AppBars  
- Campos de texto  

Assim, todos os widgets seguem um mesmo padrão visual, mantendo **coerência e identidade** no design.

### 🌈 **ColorScheme**
Organiza as cores principais da interface:
- **primary** → cor principal  
- **secondary** → cor de destaque  
- **surface** → fundo de superfícies (cards, containers, etc.)  
- **background** → fundo principal da aplicação  
- **error** → usada em mensagens de erro  

O `ColorScheme` garante contraste e acessibilidade em todos os componentes visuais.

---

## Implementação

### Arquivo `theme.dart`
O tema foi criado usando o site **Material Theme Builder**  
👉 [https://material-foundation.github.io/material-theme-builder/](https://material-foundation.github.io/material-theme-builder/)

Após exportar o tema para Flutter, foi adicionado o arquivo **`lib/theme.dart`** ao projeto, contendo o esquema de cores personalizado.

### Alteração no `main.dart`
O código foi atualizado para importar o novo tema e aplicar as cores do `MaterialTheme`:

```dart
import 'theme.dart';

MaterialApp(
  title: 'Flutter Demo',
  theme: ThemeData(
    colorScheme: MaterialTheme.lightScheme(),
    useMaterial3: true,
  ),
  darkTheme: ThemeData(
    colorScheme: MaterialTheme.darkScheme(),
    useMaterial3: true,
  ),
);
```
- Com isso, o app passou a suportar tema claro e escuro, seguindo automaticamente o modo configurado no dispositivo.
---
## Branches do projeto
- **main** → Base inicial  
- **semana3** → Testes unitários (`dart_test.dart`)  
- **semana4** → Estruturas de dados (`List` e `Map`)  
- **semana5** → Classes `Professor`, `Turma` e método de aprovação em `Historico`  
- **semana6** → Programação assíncrona com `Future` e `Stream`  
- **semana7** → Interface inicial com contador e botões  
- **semana8** → Navegação entre páginas com `Navigator` e menu lateral  
- **semana9** → Criação e estudo de componentes visuais e leiautes  
- **semana10** → Componentes interativos e botões (`ElevatedButton`, `IconButton`, `Slider`, `TextField`, etc.)
- **semana11** → Criação de temas personalizados (`theme.dart`) e aplicação de `ThemeData` com `ColorScheme`
---

✍️ Autor: [Adriano de Paula](https://github.com/adriano-de-paula)
