# netdevops-lab

Réseau virtuel de 4 routeurs (FRRouting), configuré avec Ansible, testé en CI
et supervisé avec Prometheus et Grafana.

## Architecture

```mermaid
graph LR
  r1 --- r2
  r1 --- r3
  r2 --- r3
  r3 ---|eBGP| r4
```

r1, r2, r3 : AS 65001 avec OSPF. r4 : AS 65002.

## Lancer le projet

Prérequis : Linux ou WSL2, Docker, Containerlab, Python 3.

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
sudo containerlab deploy -t topology.clab.yml
ansible-playbook -i ansible/inventory.yml ansible/deploy.yml
./scripts/test.sh
python scripts/backup.py
```

## Supervision

```bash
python scripts/exporter.py          # dans un premier terminal
export GRAFANA_PASSWORD='choisis-un-mot-de-passe'
docker compose -f monitoring/docker-compose.yml up -d
```

Grafana : http://localhost:3000 (utilisateur admin). Alertes : http://localhost:9090/alerts

## Simuler une panne

```bash
docker exec clab-lab-r1 ip link set eth1 down   # panne
docker exec clab-lab-r1 ip link set eth1 up     # réparation
```

## Arrêter

```bash
docker compose -f monitoring/docker-compose.yml down
sudo containerlab destroy -t topology.clab.yml
```
