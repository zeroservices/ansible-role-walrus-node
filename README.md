# Ansible Role: Walrus Storage Node

Deploys Walrus storage nodes using Docker Compose.

## Requirements

| Requirement | Version |
|-------------|---------|
| Ansible | >= 2.9 |
| Docker | >= 20.x |
| community.docker | latest |

## Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `walrus_server_name` | `{{ ansible_fqdn }}` | Server hostname/IP |
| `walrus_node_capacity` | `1TB` | Storage capacity |
| `walrus_node_name` | `Default Node` | Node display name |
| `walrus_docker_tag` | `testnet` | Docker image tag |
| `walrus_public_port` | `9185` | Public service port |
| `walrus_prometheus_port` | `9184` | Metrics port |

## Example Playbook

```yaml
- hosts: walrus_nodes
  roles:
    - ansible-role-walrus-storage-node
  vars:
    walrus_server_name: "mainnet.walrus.example.org"
    walrus_node_capacity: "100TB"
    walrus_node_name: "Example Node"
    walrus_docker_tag: "mainnet"
```

## Inventory Example

```yaml
walrus_nodes:
  hosts:
    mainnet.walrus.example.org:
      walrus_server_name: "mainnet.walrus.example.org"
      walrus_node_capacity: "100TB"
      walrus_node_name: "Production Node"
      walrus_docker_tag: "mainnet"
    testnet.walrus.example.org:
      walrus_server_name: "testnet.walrus.example.org" 
      walrus_node_capacity: "50TB"
      walrus_node_name: "Test Node"
      walrus_docker_tag: "testnet"
```

---

**Zero Services GmbH** | info@zeroservices.eu