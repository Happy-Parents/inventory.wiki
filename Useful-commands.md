# Restore local DB to production

## Bakup Production DB

```
ssh -i ~/.ssh/koi_vps_deployer deployer@193.169.188.144 \
  'docker exec inventory-db pg_dump -U hp_inventory -d hp_inventory_production' \
   prod_backup_$(date +%Y%m%d%H%M).sql
```

## Dump local data (no admins / active_admin_comments)

```
pg_dump -h localhost -U hp_inventory -d hp_inventory_development \
  --data-only --no-owner --no-privileges --disable-triggers \
  -t brands -t categories -t products -t stock_items -t warehouses \
  -f inventory_data.sql
```

## Sanity check the dump

```
grep -c 'COPY public' inventory_data.sql          # expect 5
grep -c 'admins\|active_admin' inventory_data.sql # expect 0
```


## Clear those tables in production

```
ssh -i ~/.ssh/koi_vps_deployer deployer@193.169.188.144 \
  'docker exec -i inventory-db psql -U hp_inventory -d hp_inventory_production -v ON_ERROR_STOP=1 \
   -c "TRUNCATE stock_items, products, categories, brands, warehouses CASCADE;"'
```

## Restore

```
ssh -i ~/.ssh/koi_vps_deployer deployer@193.169.188.144 \
  'docker exec -i inventory-db psql -U hp_inventory -d hp_inventory_production \
   -v ON_ERROR_STOP=1 --single-transaction' < inventory_data.sql
```

## Verify

```
ssh -i ~/.ssh/koi_vps_deployer deployer@193.169.188.144 \
  'docker exec -i inventory-db psql -U hp_inventory -d hp_inventory_production -c \
   "select (select count(*) from brands) brands, (select count(*) from categories) cats,
           (select count(*) from products) products, (select count(*) from stock_items) stock,
           (select count(*) from warehouses) whs, (select count(*) from admins) admins;"'
```


**Notes**: schema must already exist in production (it does, db:prepare runs on deploy) — this is data-only. --disable-triggers bypasses FK ordering issues (stock_items loads before warehouses alphabetically); hp_inventory is superuser inside the accessory container, so it's permitted. admins count in step 5 should stay at its existing production value.


# Restore local DB into Docker

## Create local DB dump

See [Dump local data](#dump-local-data-no-admins--active_admin_comments).

## REstoere not docker DB

`docker compose exec -T db psql -U hp_inventory -d hp_inventory_development < inventory_data.sql`