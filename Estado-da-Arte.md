# Estado da Arte - PyTRobot Framework

## Estrutura de Classes e Decorações

- **Classes e Decorações**: Implementação de `State`, `Action`, `Tool` e classes especiais (`_StarterState`, `_FinisherState`).
- **Registro e Uso de Decoradores**: Detalhes sobre como estas classes são registradas utilizando os decoradores `@State` e `@Transition`.

## Gerenciamento de Importações e Dependências

- **Importações Dinâmicas**: Lógica por trás do método `auto_import_classes` para importações automáticas.
- **Métodos de Registro Interno**: Discussão sobre a importação dinâmica dentro de métodos como `_register_core_states`.

## Gestão de Recursos e Camadas

- **Estrutura das Camadas**: Como as camadas `object_layer` e `dataset_layer` são gerenciadas e como os recursos são acessados.
- **Referências Circulares**: Abordagem para evitar referências circulares e proposta de mudança nos registros para a instância `PyTRobot`.

## Metodologias de Acesso e Interfaces

- **Acesso aos Recursos**: Estratégias para acesso a recursos, especialmente em `ConfigData` com `get_asset`.
- **Interfaces Seguras**: Como criar interfaces seguras para `State`, `Action` e `Tool` para interagir com os recursos.

## Refatorações e Melhorias Propostas

- **Decorador @First**: Proposta para decorar o primeiro estado com `@First`.
- **Operações de Tools**: Considerações sobre a operação e retorno de dados pelas `Tools`.

---

Essas informações representam o estado atual do desenvolvimento e as direções estratégicas para o framework PyTRobot. Este documento deve ser atualizado conforme o progresso e as novas decisões são tomadas.
