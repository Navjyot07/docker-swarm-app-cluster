2377/tcp   – cluster management
7946/tcp   – node communication
7946/udp
4789/udp   – overlay networking
80/tcp     – app traffic

## Architecture
- 1 Manager node
- 2 Worker nodes
- Overlay network
- Rolling updates
- Internal load balancing

## Setup
1. Install Docker on all nodes
2. Initialize Swarm on manager
3. Join workers
4. Deploy stack

## Scale
docker service scale swarmapp_web=5

## Rollback
docker service update --rollback swarmapp_web
