# Scanner TCP com Python Socket

Scanner de portas TCP desenvolvido em Python, com interface gráfica Tkinter. O projeto reúne conceitos de redes, conexões TCP, concorrência e geração de relatórios.

## Funcionalidades

- Varredura TCP por intervalo de portas
- Interface gráfica com Tkinter
- Execução concorrente para organizar as verificações
- Identificação de portas abertas e serviços associados
- Captura de banners quando disponível
- Exportação de resultados em TXT e CSV
- Geração de relatório em PDF
- Configuração de timeout e visualização do tempo da execução

## Tecnologias

- Python 3
- Socket
- Tkinter
- `concurrent.futures`
- ReportLab

## Instalação

Clone o repositório:

```bash
git clone https://github.com/Rafaaaaa777/Port-scanner-py.git
cd Port-scanner-py
```

Instale a dependência de geração de PDF:

```bash
pip install reportlab
```

## Execução

```bash
python port-scanner.py
```

## Uso responsável

Execute a ferramenta somente contra seu próprio equipamento, laboratórios locais ou sistemas para os quais você tenha autorização explícita. O endereço `127.0.0.1` é uma opção adequada para testes locais.

## Objetivo acadêmico

Projeto desenvolvido para praticar Redes de Computadores, TCP/IP, sockets, enumeração de serviços e programação em Python.
