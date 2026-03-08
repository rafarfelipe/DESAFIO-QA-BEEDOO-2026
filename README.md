# DESAFIO-QA-BEEDOO-2026

## Objetivo da aplicação

A aplicação tem como objetivo permitir o cadastro, a visualização em lista e o gerenciamento de cursos.

## Análise inicial da aplicação

Durante a exploração da aplicação, identifiquei que o módulo de cursos é composto principalmente por uma listagem inicial e por um formulário de cadastro. Além do fluxo principal de cadastro, também foram observados comportamentos relacionados à exclusão de cursos, feedback visual ao usuário e exibição dos dados cadastrados na listagem.

## Fluxos principais identificados

- Visualização da listagem de cursos
- Navegação para a tela de cadastro
- Cadastro de curso com dados válidos
- Exibição do curso cadastrado na listagem
- Exclusão de curso

## Pontos críticos para teste

- Validação dos campos obrigatórios
- Consistência entre data de início e data de fim
- Validação do campo número de vagas
- Exibição correta das informações cadastradas
- Exclusão de cursos
- Feedback visual apresentado ao usuário após ações do sistema

## Decisões tomadas para criação dos testes

Os testes foram estruturados com foco na qualidade da cobertura e na clareza da documentação, priorizando o fluxo principal do módulo de cursos e evitando quantidade excessiva de cenários sem evidência prática. Os casos positivos foram organizados separadamente dos bugs encontrados, de forma a facilitar a leitura e a rastreabilidade da execução.

## Raciocínio adotado durante a análise

A estratégia de análise partiu dos fluxos centrais da aplicação, com foco inicial em cadastro e listagem. Em seguida, foram avaliadas validações de formulário, consistência das informações exibidas e comportamentos inesperados observados durante a execução. Essa abordagem permitiu identificar falhas funcionais relevantes, como problemas de validação, inconsistências na exclusão de cursos e fragilidades na exibição da interface.

---

## Análise crítica e tomada de decisão

### Análise de problemas encontrados durante os testes

Durante os testes, identifiquei falhas críticas como ausência de validação de campos obrigatórios, possibilidade de cadastrar cursos com dados inconsistentes (ex: número de vagas negativo, data de fim anterior à data de início) e inconsistência na exclusão de cursos (mensagem de sucesso sem remoção real). Também observei problemas de interface, como desalinhamento visual e datas exibidas em formato não amigável.

### Identificação de possíveis vulnerabilidades

A ausência de validação adequada nos campos do formulário pode permitir o cadastro de dados inválidos, comprometendo a integridade do sistema. Além disso, a falta de tratamento correto de rotas e respostas do backend pode expor o sistema a falhas de navegação e uso indevido.

### Tomada de decisão diante de cenários reais de QA

Priorizei a documentação de bugs que afetam diretamente a experiência do usuário e a integridade dos dados. Em situações de dúvida sobre regras de negócio, optei por registrar o comportamento observado e sugerir validação adicional, sempre focando em clareza e rastreabilidade dos cenários.

### Forma de investigação de defeitos

Utilizei análise exploratória, validação de fluxos principais e negativos, inspeção de mensagens do sistema, análise do console do navegador e verificação de respostas de rede para identificar falhas técnicas e comportamentais. Sempre busquei reproduzir os bugs mais de uma vez para garantir reprodutibilidade.

---

## ✅ Casos de teste

Planilha com os cenários e casos de teste executados:  
https://docs.google.com/spreadsheets/d/1BtTUnY69ibOYTuO8PyZQxGLEyFjYK-mNtAjhrqY7eQg/edit?usp=drive_link

## 🐞 Relatório de bugs

Planilha com os bugs encontrados durante a execução:  
https://docs.google.com/spreadsheets/d/1pmeQvKQDITDMka1WVoqN6DYXp3SMlkxF7KpLY9OfMnQ/edit?usp=drive_link

## 📂 Evidências

Evidências da execução dos testes:  
https://drive.google.com/drive/folders/10J4i8g37R08E2b0NzdiUJW0qadvVPGsB?usp=drive_link

## Considerações finais

A execução priorizou fluxos centrais do módulo de cursos, validações de formulário e comportamentos críticos para a confiabilidade do sistema. A documentação foi organizada buscando objetividade, clareza e rastreabilidade entre cenários executados, bugs encontrados e respectivas evidências.
