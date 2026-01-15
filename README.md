# 🚀 Docker DevOps Básico

Aplicação HTML simples rodando dentro de um container Docker com NGINX.

## 📌 Objetivo
Projeto criado para aprendizado prático dos conceitos básicos de Docker e DevOps.

## 🛠️ Tecnologias Utilizadas
- Docker
- NGINX
- HTML
- Git

## ▶️ Como executar o projeto

```bash
docker build -t docker-devops-basico .
docker run -d -p 8080:80 docker-devops-basico
