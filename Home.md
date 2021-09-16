# Workshop CI Entrega 02 - Igor Paiva

- Foram criados 3 *stages* para os *CI jobs*: *test*, *build* e *deploy*. Cada um desses contém um *job* para o *frontend* e outro para o *backend*.

- Os dados sensíveis necessários para a execução dos jobs foram salvos em [variáveis de CI](https://docs.gitlab.com/ee/ci/variables/index.html) protegidas e mascaradas do GitLab.

- As versões do NodeJS que devem ser utilizadas nos *jobs* foi a mesma definida no `Dockerfile` de cada serviço.

- Os stages de build e deploy são executados somente na branch principal (main).

- O repositório do GitLab utilizado para executar os *CI jobs* pode ser acessado [aqui](https://gitlab.com/Igor_B/Workshop-CI-Entrega-02).

- Para acessar o último *Pipeline* executado [clique aqui](https://gitlab.com/Igor_B/Workshop-CI-Entrega-02/-/pipelines/372239159).

- Repositórios do Docker Hub:
    - Frontend: https://hub.docker.com/r/igorrunb/frontend-workshop-ci-entrega-02
    - Backend: https://hub.docker.com/r/igorrunb/backend-workshop-ci-entrega-02
