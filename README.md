# 📝 Gerador de Contrato Didático

Uma aplicação web simples, interativa e voltada para professores, criada para facilitar a elaboração, gestão e impressão de **Contratos Didáticos** com as turmas. 

O sistema garante uma base de regras essenciais para a boa convivência e permite a gestão democrática de novas regras propostas pelos alunos.

## ✨ Funcionalidades

* **Regras Base Imutáveis:** O contrato já conta com 8 regras fundamentais de convivência e zelo em sala de aula.
* **Gestão de Regras Extras:** Professores e alunos podem sugerir novas regras. O sistema possui status de "Pendente" e botão de "Aprovar" ou "Excluir". Apenas regras aprovadas entram no documento final.
* **Geração de PDF:** Exportação do contrato final diagramado e pronto para assinatura da turma utilizando a biblioteca `html2pdf.js`.
* **Integração com Firebase:** Conexão com o Firestore para:
  * Salvar contratos criados.
  * Listar contratos de diferentes turmas/professores.
  * Editar contratos existentes (continuando de onde a turma parou).
  * Excluir contratos antigos ou de teste.

## 🛠️ Tecnologias Utilizadas

* **HTML5 & CSS3:** Estrutura e estilização (Design responsivo e interface em abas).
* **JavaScript (Vanilla):** Lógica da aplicação, manipulação do DOM e geração do PDF.
* **Firebase Firestore:** Banco de dados NoSQL (BaaS) para armazenamento na nuvem.
* **html2pdf.js:** Biblioteca para converter HTML em PDF.
