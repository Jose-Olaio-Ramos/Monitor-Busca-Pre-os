# 📡 Monitor Busca Preços — Grupo Formosa

> Painel web de monitoramento em tempo real dos terminais de consulta de preços distribuídos pelo Supermercado, Farmácia e Magazine do Grupo Formosa.

![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white)
![JavaScript](https://img.shields.io/badge/Vanilla_JS-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![Status](https://img.shields.io/badge/Status-Em_Produção-00ff88?style=flat-square)

---

## Visão Geral

O Monitor Busca Preços é uma ferramenta interna desenvolvida para a equipe de TI da filial AM do Grupo Formosa. Permite visualizar em tempo real o estado de todos os terminais de consulta de preços da rede, organizados por setor, com atualização assíncrona em background — sem recarregar a página.

---

## Funcionalidades

- ✅ Monitoramento de **28 terminais** com ping de 3 métodos em cascata
- ✅ Organização por setor: **Supermercado · Farmácia · Magazine**
- ✅ Atualização assíncrona via `fetch()` — a tela não pisca nem recarrega
- ✅ Barra de progresso de disponibilidade geral com cor dinâmica
- ✅ Contador regressivo visual + botão de **verificação manual imediata**
- ✅ Mini-contador de online/offline por seção
- ✅ Cards com nome do local, código do terminal e IP sempre visíveis
- ✅ Tema dark com animações sutis de hover
- ✅ Layout responsivo — funciona no celular

---

## Mapa dos terminais

| Setor | Terminal | Local | IP |
|---|---|---|---|
| Supermercado | BP-01 | Rua 9 | `10.12.25.1` |
| Supermercado | BP-02 | Rua 11 | `10.12.25.2` |
| Supermercado | BP-03 | Rua 12 | `10.12.25.3` |
| Supermercado | BP-04 | Rua 26 | `10.12.25.4` |
| Supermercado | BP-05 | Rua 28 | `10.12.25.5` |
| Supermercado | BP-06 | Rua 30 | `10.12.25.6` |
| Supermercado | BP-07 | Rua 43 | `10.12.25.7` |
| Supermercado | BP-08 | Rua 45 | `10.12.25.8` |
| Supermercado | BP-09 | Rua 47 | `10.12.25.9` |
| Supermercado | BP-10 | Rua 48 | `10.12.25.10` |
| Supermercado | BP-11 | Rua 62 | `10.12.25.11` |
| Supermercado | BP-12 | Rua 64 | `10.12.25.12` |
| Supermercado | BP-13 | Rua 66 | `10.12.25.13` |
| Supermercado | BP-14 | Rua 85 | `10.12.25.14` |
| Supermercado | BP-15 | Rua 87 | `10.12.25.15` |
| Supermercado | BP-16 | Rua 89 | `10.12.25.16` |
| Supermercado | BP-17 | Rua 90 | `10.12.25.17` |
| Supermercado | BP-18 | Rua 99 | `10.12.25.18` |
| Supermercado | BP-19 | Rua 101 | `10.12.25.19` |
| Farmácia | BP-20 | Balcão | `10.12.25.20` |
| Magazine | BP-21 | Cameba | `10.12.25.21` |
| Magazine | BP-22 | Utilidades | `10.12.25.22` |
| Magazine | BP-23 | Feminina | `10.12.25.23` |
| Magazine | BP-24 | Cal. Masc | `10.12.25.24` |
| Magazine | BP-25 | Cal. Fem | `10.12.25.25` |
| Magazine | BP-26 | Portáteis | `10.12.25.26` |
| Magazine | BP-27 | Bicicletas | `10.12.25.27` |
| Magazine | BP-28 | Escolar | `10.12.25.28` |

---

## Stack Técnica

| Camada | Tecnologia |
|---|---|
| Backend | PHP — ping em cascata (`exec` → `shell_exec` → `fsockopen`) |
| Frontend | HTML5 + CSS3 + Vanilla JavaScript |
| Comunicação | `fetch()` assíncrono + `setInterval` |
| Dependências externas | **Nenhuma** |

---

## Como funciona o ping

O `status.php` utiliza 3 métodos em cascata para garantir resultado confiável:

```
Método 1: exec("ping -c 1 -W 1 IP")
    │
    ├── Funcionou? → retorna online/offline
    │
    └── Falhou (exec desabilitado) →

Método 2: shell_exec("ping -c 1 -W 1 IP")
    │
    ├── Encontrou "bytes from" / "TTL=" no output? → ONLINE
    ├── Encontrou "0 received" / "100% packet loss"? → OFFLINE
    │
    └── Inconclusivo →

Método 3: fsockopen(IP, porta, timeout=1)
    │
    ├── Porta respondeu? → ONLINE
    ├── errno 111 (Connection Refused)? → ONLINE (host existe)
    └── errno 113 (No route to host)? → OFFLINE
```

---

## Como usar

### Pré-requisitos
- Servidor web com **PHP** (Apache ou Nginx)
- Permissão para executar `ping` via PHP
- Acesso à rede `10.12.25.x`

### Instalação

```bash
# 1. Clone o repositório
git clone https://github.com/joseramos-ti/monitor-busca-precos.git

# 2. Copie para o diretório do servidor web
cp -r monitor-busca-precos/ /var/www/html/

# 3. Ajuste a permissão de ping (Linux)
sudo chmod +s /bin/ping

# 4. Acesse no navegador
# http://IP-DO-SERVIDOR/monitor-busca-precos/
```

### Ajustar os IPs dos terminais

Edite o array `$devices` no `status.php`:

```php
$devices = [
    ['ip' => '10.12.25.1', 'label' => 'Rua 9', 'name' => 'BP-01', 'group' => 'supermercado'],
    // ...
];
```

### Ajustar o intervalo de atualização

No `index.html`, localize:

```javascript
const CONFIG = {
  refreshInterval: 10, // segundos
};
```

---

## Estrutura do Projeto

```
monitor-busca-precos/
├── index.html    ← Interface completa (HTML + CSS + JS em um único arquivo)
└── status.php    ← Backend de ping — retorna JSON com status de cada terminal
```

---

## Autor

**José Ramos** — Analista de TI · Grupo Formosa · Belém, PA

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/joseramos-ti/)
[![E-mail](https://img.shields.io/badge/E--mail-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:ti.joseramos@gmail.com)
