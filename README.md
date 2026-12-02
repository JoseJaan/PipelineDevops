# PipelineDevops

Microsserviço em Python/FastAPI com pipeline de CI/CD no GitHub Actions e deploy em Kubernetes e Nomad.

## Aplicação

| Endpoint | Resposta |
|----------|----------|
| `GET /hello` | `Hello World` |
| `GET /health` | `{"status": "ok"}` (usado pelos health checks do Kubernetes e do Nomad) |

## Estrutura

```
app/main.py                  código da API
tests/test_main.py           testes automatizados (pytest)
Dockerfile                   imagem da aplicação (porta 8000)
k8s/deployment.yaml          Deployment com 2 réplicas e probes em /health
k8s/service.yaml             Service ClusterIP (porta 80 -> 8000)
nomad/app.nomad.hcl          job Nomad com driver docker (porta 8080 -> 8000)
.github/workflows/ci-cd.yml  pipeline de CI/CD
```

## Como executar

### Localmente

```
pip install -r requirements-dev.txt
python -m pytest
uvicorn app.main:app --port 8000
curl http://localhost:8000/hello
```

### Com Docker

```
docker build -t pipelinedevops .
docker run -p 8080:8000 pipelinedevops
curl http://localhost:8080/hello
```

### Kubernetes

Com um cluster ativo (kind, minikube ou Docker Desktop):

```
kubectl apply -f k8s/
kubectl rollout status deployment/pipelinedevops
kubectl port-forward svc/pipelinedevops 8081:80
curl http://localhost:8081/hello
```

### Nomad

Com Docker instalado:

```
sudo nomad agent -dev
nomad job run nomad/app.nomad.hcl
curl http://localhost:8080/hello
```

A imagem pode ser trocada com `-var image=usuario/pipelinedevops:tag`.

## Pipeline de CI/CD

Arquivo: `.github/workflows/ci-cd.yml`. Dispara em push e pull request na `main`.

```
test  ->  build  ->  deploy (Kubernetes + Nomad)
```

1. **test**: instala as dependências e roda o `pytest`. Se algum teste falhar, nada mais é executado.
2. **build**: só roda em push na `main`. Gera a imagem Docker, verifica se ela foi criada e publica no Docker Hub com duas tags: o SHA do commit (versão rastreável) e `latest`.
3. **deploy**: usa a imagem com a tag do commit.
   * Kubernetes: cria um cluster `kind` dentro do runner, aplica os manifestos de `k8s/`, atualiza a imagem do Deployment, espera o rollout e valida com `curl /hello`.
   * Nomad: instala o Nomad, sobe um agente em modo dev, executa o job de `nomad/` e valida com `curl /hello`.

### Decisões

* Os ambientes de deploy (kind e Nomad dev) são efêmeros e criados no próprio runner. Assim o deploy é real e verificável sem precisar de um cluster pago.
* A tag com o SHA do commit garante que o deploy usa exatamente a imagem gerada naquela execução.
* Em pull requests só os testes rodam, para não publicar imagens de código ainda não aprovado.

### Secrets necessários

Em Settings > Secrets and variables > Actions:

* `DOCKERHUB_USERNAME`: usuário do Docker Hub
* `DOCKERHUB_TOKEN`: token de acesso do Docker Hub
