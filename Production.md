# # Restore local DB to production
## Bakup Production DB
```
ssh -i ~/.ssh/koi_vps_deployer deployer@193.169.188.144 \
  'docker exec inventory-db pg_dump -U hp_inventory -d hp_inventory_production' \
   prod_backup_$(date +%Y%m%d%H%M).sql
```