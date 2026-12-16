# CARSA PostgreSQL

Entorno local de PostgreSQL para `carsa-api`.

## Inicio

```bash
cd carsa-db
cp .env.example .env
docker compose up -d
```

Comprueba el estado:

```bash
docker compose ps
```

Detén los contenedores conservando los datos:

```bash
docker compose down
```

Para eliminar también el volumen persistente:

```bash
docker compose down -v
```

## Conexión desde la API

Añade en `carsa-api/.env`:

```env
DATABASE_URL=postgresql://carsa:carsa_dev_password@127.0.0.1:5432/carsa
```

Cuando cambies las variables de `carsa-db/.env`, actualiza `DATABASE_URL` usando los mismos valores.

El puerto está limitado a `127.0.0.1` y no se expone directamente a otras interfaces de red.
