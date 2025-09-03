# Draw.io Docker Container

Este projeto configura uma instância local do Draw.io (diagrams.net) usando Docker Compose, permitindo criar e editar diagramas diretamente no seu navegador.

## 🚀 Como usar

### Pré-requisitos

- Docker
- Docker Compose

### Executando o projeto

1. Clone este repositório:
```bash
git clone https://github.com/GilsonJunio/drawio-docker.git
cd drawio-docker
```

2. Execute o container:
```bash
docker-compose up -d
```

3. Acesse no seu navegador:
```
http://localhost:60000
```

### Comandos úteis

```bash
# Iniciar o container
docker-compose up -d

# Parar o container
docker-compose down

# Ver logs
docker-compose logs -f

# Verificar status
docker-compose ps
```

## 📁 Estrutura do projeto

```
drawio/
├── docker-compose.yml  # Configuração do Docker Compose
├── .gitignore         # Arquivos a serem ignorados pelo Git
└── README.md          # Este arquivo
```

## ⚙️ Configuração

### Portas
- **Porta do host**: 60000
- **Porta do container**: 8080

### Volumes
- `./data:/var/lib/drawio` - Armazena dados persistentes do Draw.io

### Rede
- **Rede customizada**: `drawio-network` (bridge)

## 🔧 Personalização

Para alterar a porta de acesso, edite o arquivo `docker-compose.yml`:

```yaml
ports:
  - "SUA_PORTA:8080"  # Altere SUA_PORTA para a porta desejada
```

Para alterar a URL base:

```yaml
environment:
  - DRAWIO_BASE_URL=http://localhost:SUA_PORTA
```

## 📚 Sobre o Draw.io

Draw.io (agora diagrams.net) é uma ferramenta gratuita e open-source para criar diagramas online. Com esta configuração Docker, você pode:

- ✅ Executar Draw.io localmente
- ✅ Manter controle total sobre seus dados
- ✅ Trabalhar offline
- ✅ Integrar com sua infraestrutura local

## 🛠️ Troubleshooting

### Container não inicia
```bash
# Verifique os logs
docker-compose logs

# Verifique se a porta não está em uso
netstat -tlnp | grep :60000
```

### Não consegue acessar a aplicação
1. Verifique se o container está rodando: `docker-compose ps`
2. Teste a conectividade: `curl http://localhost:60000`
3. Verifique o firewall local

## 📄 Licença

Este projeto usa a imagem oficial do Draw.io. Para mais informações sobre a licença do Draw.io, visite: https://github.com/jgraph/drawio

## 🤝 Contribuição

Contribuições são bem-vindas! Sinta-se à vontade para abrir issues ou pull requests.

---

**Autor**: [GilsonJunio](https://github.com/GilsonJunio)
