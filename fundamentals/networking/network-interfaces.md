# Interfaces de Rede

## 1. O que são Interfaces de Rede?

Uma interface de rede é um componente que permite que um sistema se comunique com outros dispositivos por meio de uma rede.

Ela pode ser física, como um adaptador Ethernet, ou virtual, como uma interface de *loopback*.

## 2. Identificando Interfaces de Rede

Comando:

```bash
ip -br addr
```

Este comando exibe as interfaces de rede e seus respectivos endereços IP em um formato compacto.

### Interfaces importantes

- `lo`: Interface de *loopback*, utilizada para comunicação dentro do próprio sistema (local).
- `eth0`: Interface de rede do tipo Ethernet. Neste ambiente, ela é fornecida pelo WSL2.

## 3. Endereços IP Importantes

- `127.0.0.1`: Endereço de *loopback* IPv4.
- `::1`: Endereço de *loopback* IPv6.
- `172.16.0.0/12`: Faixa de endereços IPv4 privados.
- `0.0.0.0`: Endereço IPv4 curinga (*wildcard*), comumente usado para vincular um serviço a todas as interfaces IPv4 disponíveis.

## 4. Experimento Prático

Comando executado:

```bash
ip -br addr
```

Interfaces observadas:

| Interface | Estado | Endereço |
|---|---|---|
| lo | UNKNOWN | 127.0.0.1/8 |
| eth0 | UP | Endereço IPv4 privado |

O endereço exato foi omitido, pois este repositório pode ser público.

## 5. Pontos Principais

- Interfaces de rede permitem a comunicação entre sistemas.
- O *loopback* é utilizado para comunicação local.
- O WSL2 fornece interfaces de rede virtuais para distribuições Linux.
- O comando `ip` é útil para inspecionar a configuração de rede.

## 6. Referências

- Manual do comando `ip` no Linux: https://man7.org/linux/man-pages/man8/ip.8.html
