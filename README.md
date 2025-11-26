# FlutterApp – Semana 12

Este repositório faz parte das atividades da disciplina **Desenvolvimento de Aplicativos 1**.  
Na **Semana 12**, foi criada a branch `semana12`.

---

## 🎓 O que foi feito nesta semana

A Semana 12 foi dedicada ao estudo de **exibição de dados estruturados** no Flutter, utilizando o componente **DataTable**, um widget essencial para apresentar informações de forma organizada e profissional.

O objetivo foi:
- Criar uma lista de alunos com nome, idade e nota.
- Implementar uma nova página (`StudentsPage`) para exibir esses dados em formato de **tabela ordenável**.
- Integrar a nova página ao menu lateral (**Drawer**) já existente no app.
- Permitir que o usuário clique no cabeçalho das colunas para ordenar os dados.

---

## 📄 Arquivos criados nesta semana

### **1. lib/students.dart**
Criação da classe `Student` e de uma lista inicial com cinco alunos.

Inclui:
- Nome
- Idade
- Nota

Essa lista serve como fonte de dados para a tabela.

---

### **2. lib/students_page.dart**
Criação da página **StudentsPage**, contendo:

- `DataTable` com 3 colunas: **Nome**, **Idade**, **Nota**  
- Capacidade de **ordenar** cada coluna ao clicar no cabeçalho  
- Dupla rolagem (horizontal + vertical) para melhor visualização  
- Inclusão de `_sort()` para lidar com ordenação dinâmica  
- Estado controlado com `StatefulWidget`  

Foi utilizada a combinação:

```dart
SingleChildScrollView(
  scrollDirection: Axis.vertical,
  child: SingleChildScrollView(
      scrollDirection: Axis.horizontal,
      child: DataTable(...)
  ),
)
````

Isso garante que a tabela seja rolável independentemente das dimensões.

---

### **3. Alterações no main.dart**

O menu lateral recebeu um novo item:

```dart
ListTile(
  leading: const Icon(Icons.person),
  title: const Text('Alunos'),
  onTap: () {
    Navigator.pop(context);
    Navigator.push(
      context,
      MaterialPageRoute(builder: (_) => const StudentsPage()),
    );
  },
),
```

Agora é possível navegar até a tabela de alunos pelo Drawer.

---

## 📊 Conteúdo estudado: DataTable

Durante a semana aprendemos:

* O que é o DataTable no Flutter
* Como funciona a estrutura:

  * **DataColumn**
  * **DataRow**
  * **DataCell**
* Como ordenar colunas usando `onSort`
* Como combinar DataTable com rolagem
* Quando utilizar:

  * `DataTable` → pequenas/médias quantidades de dados
  * `PaginatedDataTable` → grandes listas

---

## 📁 Branches anteriores

* **semana2** → projeto inicial
* **semana3** → testes unitários
* **semana4** → listas e mapas
* **semana5** → POO e regras de aprovação
* **semana6** → programação assíncrona
* **semana7** → interface gráfica inicial
* **semana8** → navegação entre páginas (Navigator)
* **semana9** → leiautes e componentes
* **semana10** → botões e interações
* **semana11** → temas (ThemeData, cores e personalização)
* **semana12** → exibição de dados com DataTable

---

✍️ Autor: **Adriano de Paula**

```


