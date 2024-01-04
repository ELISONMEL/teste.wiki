<h1> Convenções <h1>

### Aqui estão algumas convenções que você deve seguir para tornar seu código mais fácil de ler.

### Verifique se uma variável é igual a uma constante

Você não precisa comparar explicitamente um valor com ```True```, ```None``` ou ```0``` - você pode simplesmente adicioná-lo à instrução ```if```. Consulte [Teste de Valor Verdadeiro para uma lista](http://docs.python.org/library/stdtypes.html#truth-value-testing) do que é considerado falso.

### Ruim:
```python
if attr == True:
    print('True!')

if attr == None:
    print('attr is None!')
```
### Bom:
```python
# Just check the value
if attr:
    print('attr is truthy!')

# or check for the opposite
if not attr:
    print('attr is falsey!')

# or, since None is considered false, explicitly check for it
if attr is None:
    print('attr is None!')
```

###Acessar um Elemento de Dicionário

Não use o método ```dict.has_key()```. Em vez disso, use a sintaxe ```x in d```, ou passe um argumento padrão para ```dict.get()```.

### Ruim:
```python
d = {'hello': 'world'}
if d.has_key('hello'):
    print(d['hello'])    # imprime 'world'
else:
    print('default_value')
```
### Bom:
```python
d = {'hello': 'world'}

print(d.get('hello', 'default_value')) # imprime 'world'
print(d.get('thingy', 'default_value')) # imprime 'default_value'

# Ou:
if 'hello' in d:
    print(d['hello'])
```
### Formas Curtas de Manipular Listas

[Compreensões de lista](http://docs.python.org/tutorial/datastructures.html#list-comprehensions) fornecem uma maneira poderosa e concisa de trabalhar com listas.

[Expressões geradoras](http://docs.python.org/tutorial/classes.html#generator-expressions) seguem quase a mesma sintaxe que as compreensões de lista, mas retornam um gerador em vez de uma lista.

Criar uma nova lista requer mais trabalho e usa mais memória. Se você apenas vai iterar pela nova lista, prefira usar um iterador.

### Ruim:
```python
# aloca desnecessariamente uma lista de todos os elementos (gpa, nome) na memória
valedictorian = max([(aluno.gpa, aluno.nome) for aluno in formandos])
```
### Bom:
```python
valedictorian = max((aluno.gpa, aluno.nome) for aluno in formandos)
```
Use compreensões de lista quando realmente precisar criar uma segunda lista, por exemplo, se precisar usar o resultado várias vezes.

Se sua lógica for muito complicada para uma compreensão de lista ou expressão geradora curta, considere usar uma função geradora em vez de retornar uma lista.

### Bom:
```python
def make_batches(itens, tamanho_lote):
    """
    >>> list(make_batches([1, 2, 3, 4, 5], batch_size=3))
    [[1, 2, 3], [4, 5]]
    """
    lote_atual = []
    for item in itens:
        lote_atual.append(item)
        if len(lote_atual) == tamanho_lote:
            yield lote_atual
            lote_atual = []
    yield lote_atual
```
Nunca use uma compreensão de lista apenas por seus efeitos colaterais.

### Ruim:
```python
[print(x) for x in sequencia]
```
### Bom:
```python
for x in sequencia:
    print(x)
```
<h2> Filtando uma lista <h2>

### Ruim:

Nunca remova itens de uma lista enquanto estiver iterando por ela.
```python
# Filtrar elementos maiores que 4
a = [3, 4, 5]
for i in a:
    if i > 4:
        a.remove(i)
```
Não faça várias passagens pela lista.

```python
while i in a:
    a.remove(i)
```
### Bom:

Use uma compreensão de lista ou expressão geradora.
```python
# compreensões criam um novo objeto de lista
valores_filtrados = [valor for valor in sequencia if valor != x]

# geradores não criam outra lista
valores_filtrados = (valor for valor in sequencia if valor != x)
```
Possíveis efeitos colaterais de modificar a lista original
Modificar a lista original pode ser arriscado se houver outras variáveis fazendo referência a ela. Mas você pode usar a atribuição de fatia se realmente quiser fazer isso.
```python
# substituir o conteúdo da lista original
sequencia[::] = [valor for valor in sequencia if valor != x]
```
<h2> Modificando os valores em uma lista <h2>
### Ruim:

Lembre-se de que a atribuição nunca cria um novo objeto. Se duas ou mais variáveis se referirem à mesma lista, alterar uma delas as altera todas.
```python
# Adicione três a todos os membros da lista.
a = [3, 4, 5]
b = a                     # a e b se referem ao mesmo objeto de lista

for i in range(len(a)):
    a[i] += 3             # b[i] também muda
```
### Bom:

É mais seguro criar um novo objeto de lista e deixar o original inalterado.
```python
a = [3, 4, 5]
b = a

# atribua a variável "a" a uma nova lista sem alterar "b"
a = [i + 3 for i in a]
```
Use enumerate() para manter uma contagem do seu lugar na lista
```python
a = [3, 4, 5]
for i, item in enumerate(a):
    print(i, item)
# imprime
# 0 3
# 1 4
# 2 5
```
A função enumerate() tem uma melhor legibilidade do que manipular um contador manualmente. Além disso, é melhor otimizada para iteradores.

<h2> Ler de um Arquivo <h2>
Use a sintaxe with open para ler arquivos. Isso fechará automaticamente os arquivos para você.

### Ruim:
```python
f = open('arquivo.txt')
a = f.read()
print(a)
f.close()
```
### Bom:
```python
with open('arquivo.txt') as f:
    for linha in f:
        print(linha)
```
A instrução with é melhor porque garantirá que você sempre feche o arquivo, mesmo se uma exceção for gerada dentro do bloco with.

<h2> Continuações de Linha <h2>
Quando uma linha lógica de código é mais longa que o limite aceito, você precisa dividi-la em várias linhas físicas. O interpretador Python unirá as linhas consecutivas se o último caractere da linha for uma barra invertida. Isso é útil em alguns casos, mas geralmente deve ser evitado devido à sua fragilidade: um espaço em branco adicionado ao final da linha, após a barra invertida, quebrará o código e pode ter resultados inesperados.

Uma solução melhor é usar parênteses ao redor de seus elementos. Deixada com um parêntese não fechado em uma linha final, o interpretador Python unirá a próxima linha até que os parênteses sejam fechados. O mesmo comportamento se aplica a chaves e colchetes.

### Ruim:
```python
my_very_big_string = """Por muito tempo eu costumava ir para a cama cedo. Às vezes, \
    quando eu apagava minha vela, meus olhos fechavam tão rapidamente que eu nem tinha \
    tempo de dizer “Estou indo dormir.”"""

from some.deep.module.inside.a.module import a_nice_function, another_nice_function, \
    yet_another_nice_function
```
### Bom:
```python
my_very_big_string = (
    "Por muito tempo eu costumava ir para a cama cedo. Às vezes, "
    "quando eu apagava minha vela, meus olhos fechavam tão rapidamente "
    "que eu nem tinha tempo de dizer “Estou indo dormir.”"
)

from some.deep.module.inside.a.module import (
    a_nice_function, another_nice_function, yet_another_nice_function)
```
No entanto, na maioria das vezes, ter que dividir uma linha lógica longa é um sinal de que você está tentando fazer muitas coisas ao mesmo tempo, o que pode prejudicar a legibilidade.