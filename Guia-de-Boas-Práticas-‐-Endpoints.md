## Descrição

Este documento tem como proposta apresentar uma análise para definição de uma estrutura organizacional e boas práticas de endpoints nas implementações de APIs. O objetivo é servir como guia para criação e refatoração, trazendo como benefícios a **manutenibilidade do código**, **organização**, **clareza de funções**, **segurança em mudanças** e base para futuras implementações.

## Objetivo

O principal objetivo desta proposta é a organização do código de forma que outros desenvolvedores, independentemente de senioridade ou experiência, possam compreender o fluxo dos endpoints e das funções relacionadas.

Essa padronização facilita a entrada de novos desenvolvedores no projeto, melhora a avaliação de *Pull Requests* e oferece uma linha de raciocínio consistente por meio de um guia básico.

---

## Estrutura de Organização dos Endpoints

A estrutura de endpoints deve seguir um **desacoplamento por responsabilidade**, com foco na separação clara de funções e em um design que favoreça a manutenção a longo prazo.

O desenvolvedor deve entender cada responsabilidade e desacoplar as funções conforme necessário.

**Observações:**

* É necessário compreender como funciona a estrutura do Django e do Django Rest Framework, que se baseia principalmente em:

  * **Model**
  * **View**
  * **Serializer**
  * **Admin**
  * **URL**

Cada um desses elementos tem uma **responsabilidade única**. Ampliar essa responsabilidade fere os princípios **S.O.L.I.D.** e pode gerar sobrecarga desnecessária no sistema.

**Resumo das responsabilidades:**

* **Model**: Define as tabelas no banco de dados.
* **View**: Controla as requisições, atuando como camada de comunicação com outras partes do sistema.
* **Serializer**: Serializa e valida dados, traduzindo requisições HTTP para Python e vice-versa. Pode substituir um DTO (*Data Transfer Object*).
* **Admin**: Personaliza o painel administrativo do Django.
* **URL**: Define as rotas que conectam controladores (*Views*) ao front-end.

**Com base nessas responsabilidades, podemos avançar para a divisão da implementação.**

---

## Responsabilidades

* Validações
* Regras de Negócio
* Modelo
* Repositório
* Mapper/Serializador
* Tipagem
* Utilitários
* Apps

Cada estrutura do projeto deve seguir essa base conforme a necessidade do caso de uso.

---

### Validações

As validações devem ser extraídas da **View**, evitando que ela acumule múltiplas responsabilidades.

O ideal é criar uma pasta `validations/` com funções ou classes declarativas para cada tipo de validação.

**Exemplo ruim (validações dentro da view):**

```python
class ExampleView(AsyncApiView):
    async def post(self, request):
        if not request.user.is_staff:
            return Response({"error": "Usuário não autorizado"})
```

**Exemplo ideal (validação separada):**

```python
# validations/user_validations.py
class UserValidations:
    @staticmethod
    def is_staff(user):
        return user and getattr(user, "is_staff", False)
```

```python
# view
class ExampleView(AsyncApiView):
    async def post(self, request):
        if not UserValidations.is_staff(request.user):
            return Response({"error": "Usuário não autorizado"})
```

---

### Regras de Negócio

A lógica de negócio deve ser centralizada em **services** ou **use-cases**, deixando a View apenas como processadora da requisição.

**Exemplo ruim (lógica dentro da view):**

```python
class ExampleView(AsyncApiView):
    async def get(self, request):
        data = await Database.query({"active": True})
        return Response(data)
```

**Exemplo ideal (lógica em service):**

```python
# services/example_service.py
async def get_active_items():
    return await Database.query({"active": True})
```

```python
# view
class ExampleView(AsyncApiView):
    async def get(self, request):
        data = await get_active_items()
        return Response(data)
```

---

### Modelo

O **Model** define a estrutura das tabelas e é usado como base para consultas no repositório.

**Exemplo:**

```python
class Notification(models.Model):
    id = models.UUIDField(primary_key=True, default=uuid.uuid4, editable=False)
    title = models.CharField(max_length=255)
    message = models.TextField()
    status = models.CharField(
        max_length=50, 
        choices=[("new", "New"), ("read", "Read"), ("archived", "Archived")],
        default="new"
    )
    created_at = models.DateTimeField(auto_now_add=True)
```

---

### Repositório

O repositório é a camada de acesso ao banco.
No Django, o ORM já fornece `objects`, mas em alguns casos (ex.: MongoDB), pode ser necessário criar uma camada manual.

**Exemplo usando ORM do Django:**

```python
Notification.objects.filter(status="new").order_by("-created_at").all()
```

**Exemplo de repositório para MongoDB:**

```python
class MongoRepository:
    def __init__(self, collection):
        self.collection = collection

    async def find_many(self, query):
        return await self.collection.find(query).to_list(length=None)
```

---

### Mapper/Serializer

Os **serializers** transformam dados entre modelos e formatos como JSON, além de validar a entrada.

**Exemplo:**

```python
class NotificationSerializer(serializers.ModelSerializer):
    class Meta:
        model = Notification
        fields = ["id", "title", "message", "status", "created_at"]
```

---

### Tipagem

A tipagem garante consistência nos dados e reduz erros silenciosos, comuns em linguagens de tipagem dinâmica.

**Exemplo com TypedDict:**

```python
from typing import TypedDict, List

class MessageDict(TypedDict, total=False):
    id: str
    content: str
    sender_id: int
    timestamp: str

class MessageListResult(TypedDict, total=False):
    messages: List[MessageDict]
    total: int
```

---

### Utilitários

Funções auxiliares, de uso genérico e sem responsabilidade de domínio, devem ser isoladas em uma pasta `utils/`.

**Exemplo:**

```python
import random

class CodeGenerator:
    @staticmethod
    def generate_code():
        return random.randint(100000, 999999)
```

---

### Apps

Cada **app** deve ser modularizado e responsável por um único domínio, como `accounts`, `notifications`, `chat`.

Todos devem ser registrados no `settings.py`, garantindo o **Single Source of Truth** da aplicação.

---

## Conclusão

Este documento propõe uma padronização para implementação de endpoints e boas práticas em APIs.