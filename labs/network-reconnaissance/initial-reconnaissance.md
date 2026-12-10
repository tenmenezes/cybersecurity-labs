# Reconhecimento Inicial de Rede

## Objetivo

Compreender o ambiente de rede local e identificar serviços que estejam aguardando conexões (em escuta) no sistema.

Todos os experimentos foram realizados em um ambiente Kali Linux local.

## 1. Configuração de Rede

Comando:

```bash
ip -br addr
```

Objetivo:

Identificar as interfaces de rede disponíveis e seus respectivos endereços IP atribuídos.

## 2. Tabela de Roteamento

Comando:

```bash
ip route
```

Objetivo:

Inspecionar a tabela de roteamento do sistema e identificar o gateway padrão.

Conceitos importantes:

- Rota padrão (default route)
- Gateway
- Interface de rede
- Endereço IP de origem

## 3. Serviços em Escuta (Listening Services)

Comando:

```bash
sudo ss -lntup
```

Objetivo:

Identificar sockets TCP e UDP que estejam aguardando conexões no sistema.

Parâmetros:

| Parâmetro | Significado |
|---|---|
| `-l` | Sockets em escuta (listening) |
| `-n` | Endereços e portas em formato numérico |
| `-t` | Sockets TCP |
| `-u` | Sockets UDP |
| `-p` | Processos associados |

Observação:

Foi detectado um serviço relacionado a DNS na porta 53, vinculado a um endereço privado associado ao WSL2.

Também foi detectado um serviço UDP na porta 323, comumente associado à sincronização de horário via Chrony.

## 4. Varredura de Portas TCP

Comando:

```bash
nmap -sT -sV 127.0.0.1
```

Objetivo:

Executar uma varredura do tipo "TCP Connect Scan" no endereço de loopback local e tentar identificar os serviços e suas respectivas versões.

Parâmetros:

| Parâmetro | Significado |
|---|---|
| `-sT` | Varredura TCP Connect (TCP Connect Scan) |
| `-sV` | Detecção de serviço e versão |
| `127.0.0.1` | Endereço de loopback local |

Resultado:

- O host estava acessível.
- As 1.000 portas TCP padrão verificadas foram reportadas como fechadas.
- Nenhuma porta TCP aberta foi identificada nesta varredura. ## 5. Observação Importante

Os comandos `ss` e `nmap` forneceram perspectivas diferentes.

O `ss` inspecionou os sockets locais, enquanto o Nmap testou a conectividade TCP com o endereço IP de destino especificado.

O serviço DNS detectado pelo `ss` estava vinculado a um endereço IP diferente de `127.0.0.1`.

Portanto, os resultados não são contraditórios.

## 6. O que aprendi

- Como identificar interfaces de rede.
- Como inspecionar informações de roteamento.
- Como identificar serviços em escuta (*listening services*).
- Como realizar uma varredura TCP básica com o Nmap.
- Por que o endereço IP de destino é importante durante o reconhecimento de rede.

## 7. Referências

- Guia de Referência do Nmap: https://nmap.org/book/man.html
- Manual do `ss` no Linux: https://man7.org/linux/man-pages/man8/ss.8.html
- Manual do `ip` no Linux: https://man7.org/linux/man-pages/man8/ip.8.html
