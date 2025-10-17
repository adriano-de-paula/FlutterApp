# FlutterApp - Semana 10

Este repositório faz parte das atividades da disciplina **Desenvolvimento de Aplicativos 1**.  
Na **Semana 10**, foi criada a branch `semana10`.

## O que foi feito nesta semana
- Continuação do desenvolvimento do arquivo **`lib/components.dart`**, iniciado nas semanas anteriores.  
- Introdução aos **componentes interativos (botões e campos de entrada)** do Flutter.  
- Aprendizado sobre como cada tipo de botão reage às ações do usuário e como combinar esses componentes na interface.

## Componentes estudados

### 1. **Botões Comuns**
Foram explorados os principais tipos de botões do Flutter:
- **ElevatedButton** → Botão com destaque e sombra, usado para ações principais.  
- **FilledButton** → Botão preenchido, ideal para ações secundárias.  
- **OutlinedButton** → Botão com borda e fundo transparente.  
- **TextButton** → Botão apenas com texto, sem destaque visual.  
Cada um deles foi implementado com ícones e rótulos para demonstrar as diferenças visuais e funcionais.

### 2. **IconButton**
Botão representado apenas por um ícone.  
Usado para ações rápidas, como *Curtir*, *Favoritar* e *Download*, incluindo exemplos com cores e *tooltips*.

### 3. **SegmentedButton**
Criação de um botão segmentado com três opções (A, B, C).  
Permite selecionar uma entre várias opções, alterando o valor conforme o clique.

### 4. **Badge**
Exibição de contadores e selos informativos, por exemplo:
- Notificações com número de itens.  
- Indicação de novos produtos.

### 5. **AlertDialog**
Criação de uma janela de alerta simples com título, conteúdo e botão de fechamento.

### 6. **Checkbox**
Caixa de seleção que alterna entre marcado e desmarcado.  
No exemplo, utilizada para aceitar termos de uso.

### 7. **Chip e InputChip**
Pequenos componentes para destacar categorias ou informações.  
Incluem versões com avatar, opção selecionável e `ChoiceChip`.

### 8. **Menu e DropdownButton**
Elementos que exibem listas de opções:
- **PopupMenuButton** → Exibe opções em menu flutuante.  
- **DropdownButton** → Menu suspenso com seleção única.

### 9. **Radio**
Permite selecionar apenas uma opção entre várias (A, B, C).

### 10. **Slider**
Controle deslizante para ajustar valores entre 0 e 100, exibindo o valor atual.

### 11. **Switch**
Alternância entre estados “Ligado” e “Desligado”, semelhante a um botão de energia.

### 12. **TextField**
Campo de texto com rótulo e ícone, usado para entrada de informações.  
Exibe dinamicamente o conteúdo digitado.

---

## Estrutura geral
Todos os componentes foram exibidos dentro da página:
- **`ComponentsPage`**, com `SingleChildScrollView` para rolagem vertical.  
- Cada item identificado por um **título numerado** e separado por `SizedBox` para espaçamento.  
- O tema principal da interface manteve tons de **roxo (DeepPurple)**, seguindo o padrão visual do app.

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

---

✍️ Autor: [Adriano de Paula](https://github.com/adriano-de-paula)

