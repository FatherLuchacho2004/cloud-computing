# Storingsmelder op Kubernetes

Een kleine webapplicatie om storingen te melden, met PostgreSQL als database. Alles draait in Kubernetes:

- de configuratie staat in een **ConfigMap** (`k8s/configmap.yaml`)
- het databasewachtwoord staat in een **Secret** dat niet in deze repo zit
- de data van PostgreSQL staat op een **PersistentVolumeClaim** (`k8s/db-pvc.yaml`) en overleeft een herstart van de database

## Wat je nodig hebt

- Een draaiende Kubernetes-cluster met een default StorageClass (controleer met `kubectl get storageclass`)
- `kubectl`, verbonden met die cluster
- `git`

## 1. Repo clonen

```powershell
git clone https://github.com/FatherLuchacho2004/cloud-computing.git
cd cloud-computing
```

## 2. Secret aanmaken

Het wachtwoord van de database staat bewust niet in Git. `k8s/secret.yaml` staat in `.gitignore`. Maak het bestand zelf aan vanuit het voorbeeld:

```powershell
Copy-Item k8s/secret.example.yaml k8s/secret.yaml
```

(Op Linux of macOS: `cp k8s/secret.example.yaml k8s/secret.yaml`)

Open `k8s/secret.yaml` en vul een wachtwoord in bij `POSTGRES_PASSWORD`, bijvoorbeeld:

```yaml
stringData:
  POSTGRES_PASSWORD: eenwachtwoord123
```

Gebruik alleen letters en cijfers. Het wachtwoord komt in een `DATABASE_URL` terecht, en tekens zoals `@ : / # ? %` breken die URL.

## 3. Alles starten

```powershell
kubectl apply -f k8s/
kubectl get pods -w
```

De app-pods staan de eerste halve minuut soms op `Error`, `CrashLoopBackOff` of `CreateContainerConfigError`. Dat is normaal: `kubectl apply` maakt de bestanden in alfabetische volgorde aan, en de app start sneller dan de database. Kubernetes probeert opnieuw tot alles draait.

Als alle pods op `Running` staan, stop je het meekijken met Ctrl+C:

```
db-...               1/1   Running
storingsmelder-...   1/1   Running
storingsmelder-...   1/1   Running
```

## 4. De applicatie openen

Laat dit commando in een apart venster draaien:

```powershell
kubectl port-forward service/storingsmelder 8000:80
```

Open daarna http://localhost:8000 in je browser, of controleer de health-check:

```powershell
curl.exe http://localhost:8000/health
```

Een port-forward hangt aan één pod. Na een `kubectl rollout restart` of na het verwijderen van pods valt hij weg. Start hem dan opnieuw.

## Opruimen

```powershell
kubectl delete -f k8s/
```

Hiermee verdwijnt ook de PersistentVolumeClaim, en door de reclaim policy `Delete` ook alle data. Bij een volgende `kubectl apply -f k8s/` begint de database leeg.

## Structuur

```
k8s/
  configmap.yaml          niet-geheime configuratie (titel, databasenaam, gebruiker, host)
  secret.example.yaml     voorbeeld voor het Secret, zonder wachtwoord
  secret.yaml             NIET in Git, maak je zelf aan (stap 2)
  deployment.yaml         de applicatie (2 replicas)
  db-deployment.yaml      PostgreSQL 18, met volume en Recreate-strategie
  db-pvc.yaml             PersistentVolumeClaim voor de databasedata
  ...                     Services
oefening/
  whoami.yaml             oefening met ConfigMap (stap 1 van het labo)
  whoami-config.yaml
```

## Problemen

| Wat je ziet | Wat je doet |
|---|---|
| `CreateContainerConfigError` blijft staan | Het Secret bestaat niet. Controleer stap 2 en `kubectl get secret storingsmelder-secret` |
| `password authentication failed` in `kubectl logs deployment/storingsmelder` | De database heeft een ander wachtwoord, van een eerdere start op hetzelfde volume. `kubectl delete -f k8s/` en daarna `kubectl apply -f k8s/` |
| Internal Server Error in de browser | `kubectl rollout restart deployment/storingsmelder`, zodat de app de tabel opnieuw aanmaakt |
| PVC blijft op `Pending` | `kubectl describe pvc db-data`. `waiting for first consumer` is normaal tot de db-pod start |
