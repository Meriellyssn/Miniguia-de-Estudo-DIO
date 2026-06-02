# Miniguia de Estudos de Python com NotebookLM 🐍

## 📝 Contexto e Objetivos
Este repositório foi desenvolvido como o primeiro desafio de projeto do bootcamp da DIO.me. O objetivo principal é utilizar o Google NotebookLM como uma ferramenta de aprendizagem ativa, aplicando engenharia de prompts e curadoria de fontes para consolidar meus estudos iniciais na linguagem Python. O foco deste caderno temático foi compreender a lógica de programação, variáveis, entrada/saída de dados, conversões de tipos e manipulação básica de arquivos.

## 📚 Curadoria de Fontes
Para alimentar o NotebookLM com dados técnicos de alta qualidade, selecionei as seguintes fontes:
1. **Livro:** *Introdução à Programação com Python: Algoritmos e lógica de programação para iniciantes* – Nilo Ney Coutinho Menezes.
2. **Livro:** *Python do ZERO à Programação Orientada a Objetos* – Fernando Belomé Feltrin.
3. **Documentação Oficial:** *A Biblioteca Padrão do Python (A documentação oficial em pt-br)* - [docs.python.org/pt-br/3.14/library](https://docs.python.org/pt-br/3.14/library/index.html).

## 🤖 Engenharia de Prompts e Cicatrizes (Troubleshooting)
Durante a interação com o NotebookLM, testei diferentes estratégias de comandos para extrair explicações didáticas e exemplos práticos baseados estritamente nas fontes enviadas.

* **Prompt 1 (Tentativa Simples):** *"Como funciona a entrada e saída de dados em Python?"*
  * **Resultado / Cicatriz:** A IA explicou detalhadamente os conceitos teóricos das funções `input()` e `print()`, e até citou a manipulação de arquivos com `open()`. No entanto, a resposta ficou puramente conceitual e textual, sentindo falta de exemplos de código práticos e aplicados para fixar o conhecimento.
  
* **Prompt 2 (Refinado - Sucesso):** *"Com base na resposta anterior e nos livros de Python anexados, atue como um tutor didático e faça o seguinte:
  1 Forneça um exemplo prático de código em Python demonstrando a entrada de dados (com a conversão de tipo necessária), uma operação matemática simples e a saída de dados usando f-strings. Comente cada linha do código.
  2 Crie um exemplo simples de código mostrando como abrir um arquivo txt, escrever uma linha nele e fechá-lo.
  3 Monte um pequeno Glossário com 3 termos técnicos citados na resposta anterior."*
  * **Resultado / Cicatriz:** Perfeito. O prompt estruturado forçou a IA a agir como um tutor. Ela transformou a teoria anterior em dois blocos de códigos impecáveis e comentados linha por linha, facilitando a compreensão prática de como as funções interagem.

## 📖 Miniguia de Estudo (Entrega Final)

### 🔹 1. Exemplo Prático: Entrada, Operação e Saída (com f-strings)
```python
# A função input() exibe a mensagem e pausa o programa esperando o usuário digitar algo.
# Como o input() sempre devolve o dado no formato de texto (string), envolvemos ele com a função int()
# para converter imediatamente esse texto digitado em um número inteiro.
ano_nascimento = int(input("Digite o ano em que você nasceu: "))

# Aqui criamos a variável 'ano_atual' e atribuímos a ela o valor numérico inteiro de 2026.
ano_atual = 2026

# Realizamos uma operação matemática simples de subtração (-) usando as duas variáveis numéricas.
# O resultado dessa conta é guardado na nova variável chamada 'idade'.
idade = ano_atual - ano_nascimento

# Usamos a função print() com uma f-string (indicada pela letra 'f' antes das aspas).
# Isso nos permite injetar os valores das variáveis diretamente dentro do texto usando as chaves {}.
print(f"Você nasceu em {ano_nascimento}, portanto você faz {idade} anos de idade neste ano!")
```
### 🔹 2. Exemplo Prático: Manipulação de Arquivos de Texto
```python
# 1. ABERTURA: A função open() abre o arquivo chamado "anotacoes.txt".
# O parâmetro "w" (write) indica o modo de escrita. Se o arquivo não existir, o Python o criará; se existir, seu conteúdo será apagado e reescrito.
arquivo = open("anotacoes.txt", "w")

# 2. OPERAÇÃO: O método .write() escreve a string desejada dentro do arquivo aberto.
# O comando '\n' no final serve para forçar uma quebra de linha após a frase.
arquivo.write("Primeira anotação gravada com sucesso no meu arquivo.\n")

# 3. FECHAMENTO: O método .close() encerra a conexão com o arquivo.
# É fundamental fechar o arquivo para garantir que os dados sejam salvos fisicamente e liberar a memória do computador.
arquivo.close()
```
🔹 3. Glossário Técnico
Casting / Conversão de Tipos: Na programação, os dados são categorizados por tipo (como textos/strings ou números inteiros) e não podemos misturá-los em cálculos. O casting é o ato de converter explicitamente um tipo de dado em outro. O exemplo clássico é converter a entrada de texto do usuário capturada pela função input() em um número inteiro usando a função int(), permitindo que operações matemáticas sejam feitas corretamente.

F-strings: É uma sintaxe atual e moderna do Python para formatar e compor a exibição de mensagens. Ao se colocar a letra f imediatamente antes de iniciar as aspas do texto, o programador ganha a capacidade de colocar variáveis, e até mesmo fazer operações matemáticas inteiras, diretamente dentro de chaves {} no meio da frase, o que deixa o código muito mais limpo e legível.

Quebra de Linha (\n): É um comando/caractere de controle utilizado dentro de strings no Python para sinalizar que o texto deve continuar na linha de baixo (passar para uma nova linha). Ele é altamente utilizado não só para organizar a exibição de mensagens longas na tela do usuário, mas também para separar devidamente as linhas no momento em que estamos escrevendo e estruturando dados dentro de um arquivo .txt no disco.

🔹 4. Prompts Reutilizáveis para Revisões Futuras
"Com base nos capítulos sobre operadores e variáveis dos livros fornecidos, crie 3 exercícios práticos de fixação (com gabarito oculto) para eu testar minha lógica."

"Explique o que causa o erro clássico 'ValueError: invalid literal for int() with base 10' e como posso evitá-lo ao usar a função input()."
