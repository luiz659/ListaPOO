🧩 Projeto Java – Classes e Testes (POO)
📘 Descrição Geral

Este projeto foi desenvolvido em Java para praticar Programação Orientada a Objetos (POO), abordando conceitos como encapsulamento, atributos, métodos, construtores e validações.

O projeto contém diversas classes que simulam situações do dia a dia, como contas bancárias, funcionários, temperatura, músicas, produtos em estoque, entre outros.
Também há uma classe principal (Principal.java) responsável por executar testes para cada uma dessas classes.

🗂️ Estrutura do Projeto
src/
 ├── fag/
 │   └── Principal.java
 └── fag/objetos/
     ├── BicicletaAlugada.java
     ├── ContaBancaria.java
     ├── ContaLuz.java
     ├── Funcionario.java
     ├── Musica.java
     ├── PessoasIMC.java
     ├── ProdutoEstoque.java
     ├── Retangulo.java
     └── Temperatura.java

⚙️ Classes e Suas Funções
🏦 ContaBancaria

Representa uma conta bancária com titular e saldo.
Permite realizar operações de depósito e saque, com validações que impedem valores inválidos ou saldo negativo.

🎬 Filme

Classe utilizada para representar um filme com título e avaliação.
Inclui atributos e métodos de acesso para manipular suas informações.

👨‍💼 Funcionario

Armazena informações sobre um funcionário, como nome e salário.
Possui um método para aumentar o salário com base em um percentual fornecido.

📏 Retangulo

Modela um retângulo com base em sua largura e altura.
Inclui métodos para calcular área e perímetro, com validações para evitar medidas inválidas.

🎵 Musica

Representa uma música com título e duração em segundos.
Contém método que formata a duração em minutos e segundos para melhor exibição.

⚖️ PessoasIMC

Realiza o cálculo do Índice de Massa Corporal (IMC) e retorna a classificação correspondente (como "Normal", "Sobrepeso", "Obesidade grau I", etc.).
Utiliza atributos de peso e altura, com validações de valores positivos.

💡 ContaLuz

Classe que calcula o valor total de uma conta de energia elétrica.
Multiplica o consumo em kWh pelo valor por kWh, fornecendo o total a ser pago.

🚲 BicicletaAlugada

Simula o aluguel de uma bicicleta com base na quantidade de horas e valor cobrado por hora.
O método principal calcula o valor total do aluguel.

📦 ProdutoEstoque

Gerencia o estoque de um produto, armazenando nome e quantidade disponível.
Inclui métodos para adicionar e remover unidades, atualizando a quantidade total.

🌡️ Temperatura

Realiza conversões entre Celsius, Fahrenheit e Kelvin.
Possui validação que impede valores abaixo do zero absoluto.

▶️ Principal.java

A classe Principal contém métodos nomeados como atividadeUm() até atividadeDez(), cada um responsável por testar uma das classes criadas.

No método main(), é possível ativar ou desativar as atividades desejadas apenas comentando ou descomentando as chamadas dos métodos.

💻 Como Executar

Abra o projeto em uma IDE Java (Eclipse, IntelliJ ou VS Code).

Certifique-se de que os pacotes estão organizados corretamente dentro do diretório src.

Compile o projeto e execute o arquivo Principal.java.

No método main(), ative as atividades que deseja testar.

🧠 Conceitos Trabalhados

Classes e Objetos

Encapsulamento (private, getters e setters)

Construtores com e sem parâmetros

Métodos com validação

Cálculos simples com retorno de valores

Impressão formatada de resultados

Organização de pacotes e modularidade

✨ Autor

Luiz Otávio Rosa
💻 Projeto desenvolvido para prática de Programação Orientada a Objetos (POO) em Java – F.A.G.
