# Guia das melhores práticas (BOBP) para Python #

## Geral ## 

### Valores ### 

* "Construa ferramentas para outras pessoas que você deseja que sejam construídas para você." -Kenneth Reitz
* "A simplicidade é sempre melhor que a funcionalidade." - Pieter Hintjens
* "Adequar-se ao caso de uso de 90%. Ignore os que dizem que não." -Kenneth Reitz
* "Bonito é melhor que feio." -PEP [20](http://www.python.org/dev/peps/pep-0020/)
* "Crie para código aberto." (mesmo para projetos de código fechado)

### Diretrizes Gerais de Desenvolvimento ###

* “Explícito é melhor que implícito” – [PEP 20](http://www.python.org/dev/peps/pep-0020/)
* "A legibilidade conta." -PEP [20](http://www.python.org/dev/peps/pep-0020/)
* "Qualquer um pode consertar qualquer coisa." - [Documentos de desenvolvimento da Khan Academy](https://sites.google.com/a/khanacademy.org/forge/for-developers)
* Corrija cada [janela quebrada](http://www.artima.com/intv/fixit2.html) (design ruim, decisão errada ou código ruim) assim que for descoberta .
* "Agora é melhor do que nunca." -PEP [20](http://www.python.org/dev/peps/pep-0020/)
* Teste implacavelmente. Escreva documentos para novos recursos.
* Ainda mais importante que o Desenvolvimento Orientado a Testes - Desenvolvimento Orientado a Humanos
* Estas diretrizes podem – e provavelmente irão – mudar.

## Em particular ##

### Estilo ###
Siga [o PEP 8](http://www.python.org/dev/peps/pep-0008/) , quando for sensato.

## Nomeação ###

* Variáveis, funções, métodos, pacotes, módulos
   * `lower_case_with_underscores`
* Classes e Exceções
   * `CapWords`
* Métodos protegidos e funções internas
   * `_single_leading_underscore(self, ...)`
* Métodos privados
   * `__double_leading_underscore(self, ...)`
* Constantes
   * `ALL_CAPS_WITH_UNDERSCORES`

###### Diretrizes Gerais de Nomenclatura ######

Evite variáveis ​​de uma letra (especialmente , `l`, `O`) `I`.

*Exceção* : Em blocos muito curtos, quando o significado é claramente visível no contexto imediato

**Bom**
```python
for e in elements:
    e.mutate()
```
Evite rotulagem redundante.

**Sim**
```python
import audio

core = audio.Core()
controller = audio.Controller()
```

**Não**
```python
import audio

core = audio.AudioCore()
controller = audio.AudioController()
```
Prefira "notação reversa".

**Sim**
```python
elements = ...
elements_active = ...
elements_defunct = ...
```

**Não**
```python
elements = ...
active_elements = ...
defunct_elements ...
```
Evite métodos getter e setter.

**Sim**
```python
person.age = 42
```

**Não**
```python
person.set_age(42)
```
#### Identação (Recuo)

Use 4 espaços – nunca tabulações. Já disse o suficiente.

#### Importações
Importe módulos inteiros em vez de símbolos individuais dentro de um módulo. Por exemplo, para um módulo de nível superior canteenque possui um arquivo `canteen/sessions.py`

**Sim**

```python
import canteen
import canteen.sessions
from canteen import sessions
```

**Não**

```python
from canteen import get_user  # Symbol from canteen/__init__.py
from canteen.sessions import get_session  # Symbol from canteen/sessions.py
```

*Exceção*: para código de terceiros onde a documentação diz explicitamente para importar símbolos individuais.

*Justificativa*: Evitar importações circulares. Veja [aqui](https://github.com/Khan/style-guides/blob/master/style/python.md#imports).

Coloque todas as importações no topo da página com três seções, cada uma separada por uma linha em branco, nesta ordem:

1. Importações do sistema
2. Importações de terceiros
3. Importações de árvore de origem local

*Justificativa*: Deixar claro de onde vem cada módulo.

#### Documentation

Siga as diretrizes de doutrina do[PEP 257][]'. [O texto reestruturado](http://docutils.sourceforge.net/docs/user/rst/quickref.html) e o [Sphinx](http://sphinx-doc.org/) podem ajudar a aplicar esses padrões.

Use docstrings de uma linha para funções óbvias.

```python
"""Retorne o nome do caminho de ``foo``."""
```
Documentos multilinhas devem incluir
* Linha de resumo
* Caso de uso, se apropriado
* Argumentos
* Tipo de retorno e semântica, a menos que ```None``` seja retornado

```
"""Treine um modelo para classificar Foos e Bars.

Usage::

    >>> import klassify
    >>> data = [("green", "foo"), ("orange", "bar")]
    >>> classifier = klassify.train(data)

:param train_data: Uma lista de tuplas no formato ``(color, label)``.
:rtype: A :class:`Classificador <Classificador>`
"""
```
Notes

- Use palavras de ação ("Return") em vez de descrições ("Returns").
- Documente`__init__` métodos na documentação da classe.

```python
class Person(object):
    """Uma representação simples de um ser humano.

    :param name: A string, the person's name.
    :param age: An int, the person's age.
    """
    def __init__(self, name, age):
        self.name = name
        self.age = age
```
##### Nos comentários

Use-os com moderação. Prefira a legibilidade do código a escrever muitos comentários. Freqüentemente, pequenos métodos são mais eficazes que comentários.

*Não*

```python
# Se o sinal for um sinal de pare,
if sign.color == 'red' and sign.sides == 8:
    stop()
```

*Sim*

```python
def is_stop_sign(sign):
    return sign.color == 'red' and sign.sides == 8

if is_stop_sign(sign):
    stop()
```
Ao escrever comentários, lembre-se: "Strunk e White aplicam-se."- [PEP 8][]
### Comprimentos de linha

Não se estresse com isso. 80-100 caracteres estão bem.

Use parênteses para continuações de linha.

```python
wiki = (
    "The Colt Python is a .357 Magnum caliber revolver formerly manufactured "
    "by Colt's Manufacturing Company of Hartford, Connecticut. It is sometimes "
    'referred to as a "Combat Magnum". It was first introduced in 1955, the '
    "same year as Smith & Wesson's M29 .44 Magnum."
)
```
### Teste

Esforce-se para obter 100% de cobertura de código, mas não fique obcecado com a pontuação de cobertura.

#### Diretrizes gerais de teste

- Use nomes longos e descritivos. Isso muitas vezes evita a necessidade de doutrinas nos métodos de teste.
- Os testes devem ser isolados. Não interaja com um banco de dados ou rede real. Use um banco de dados de teste separado que seja destruído ou use objetos simulados.
- Prefira [fábricas](https://github.com/rbarrois/factory_boy) a luminárias.
- Nunca deixe passar testes incompletos, caso contrário você corre o risco de esquecê-los. Em vez disso, adicione um espaço reservado como `assert False, "TODO: finish me"`.

#### Testes unitários

- Concentre-se em um pouquinho de funcionalidade.
- Deve ser rápido, mas um teste lento é melhor do que nenhum teste.
- Muitas vezes faz sentido ter uma classe de caso de teste para uma única classe ou modelo.

```python
import unittest
import factories

class PersonTest(unittest.TestCase):
    def setUp(self):
        self.person = factories.PersonFactory()

    def test_has_age_in_dog_years(self):
        self.assertEqual(self.person.dog_years, self.person.age / 7)
```
### Testes Funcionais

Os testes funcionais são testes de nível superior que estão mais próximos de como um usuário final interagiria com seu aplicativo. Eles normalmente são usados ​​para aplicativos web e GUI.

* Escreva testes como cenários. Os nomes dos casos de teste e dos métodos de teste devem ser lidos como uma descrição de cenário.
* Use comentários para escrever histórias *antes de escrever o código de teste*.

```python
import unittest

class TestAUser(unittest.TestCase):

    def test_can_write_a_blog_post(self):
        # Goes to the her dashboard
        ...
        # Clicks "New Post"
        ...
        # Fills out the post form
        ...
        # Clicks "Submit"
        ...
        # Can see the new post
        ...
```
Observe como o caso de teste e o método de teste são lidos juntos, como "Teste Um usuário pode escrever uma postagem no blog".

## Inspired by...

- [PEP 20 (O Zen do Python)][PEP 20]
- [PEP 8 (Guia de estilo para Python)][PEP 8]
- [O Gia do Hitchiker's para Python][python-guide]
- [Documentos de desenvolvimento da Khan Academy][Khan Academy Development Docs]
- [Padrões de práticas recomendadas de Python][Python Best Practice Patterns]
- [Sensibilidades Pythonicas][Pythonic Sensibilities]
- [O Programador pragmático][The Pragmatic Programmer]
- e muitos outros bits e bytes

[Pythonic Sensibilities]: http://www.nilunder.com/blog/2013/08/03/pythonic-sensibilities/
[Python Best Practice Patterns]: http://youtu.be/GZNUfkVIHAY
[python-guide]: http://docs.python-guide.org/en/latest/
[PEP 20]: http://www.python.org/dev/peps/pep-0020/
[PEP 257]: http://www.python.org/dev/peps/pep-0257/
[PEP 8]: http://www.python.org/dev/peps/pep-0008/
[Khan Academy Development Docs]: https://sites.google.com/a/khanacademy.org/forge/for-developers
[The Pragmatic Programmer]: http://www.amazon.com/The-Pragmatic-Programmer-Journeyman-Master/dp/020161622X/ref=sr_1_1?ie=UTF8&qid=1381886835&sr=8-1&keywords=pragmatic+programmer