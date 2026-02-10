# Technical Runbook: Noodles Crypto Analytics

## System Overview

Python-based ETL pipeline loading currency data into SQL Server data warehouse,
with Power BI dashboards for executive reporting.

## Daily Operations

### 1. Manual ETL Execution

# Activate Python environment
source venv/bin/activate  # or venv\Scripts\activate on Windows

# Run complete pipeline
cd scripts
python run_full_pipeline.py

**Expected Duration**: 5-10 minutes  
**Success Indicators**:

- Exit code: 0
- Log file shows "Pipeline Finished Successfully"
- No errors in `logs/` directory

### 2. Automated Execution (Cron/Task Scheduler)

**Linux/Mac (cron):**

```bash
# Run daily at 6 AM
0 6 * * * cd /path/to/noodles-analytics/scripts && /path/to/venv/bin/python run_full_pipeline.py
```

**Windows (Task Scheduler):**

- Open Task Scheduler
- Create Basic Task: "Noodles ETL"
- Trigger: Daily at 6:00 AM
- Action: Start program
  - Program: `C:\path\to\venv\Scripts\python.exe`
  - Arguments: `run_full_pipeline.py`
  - Start in: `C:\path\to\noodles-analytics\scripts\`

### 3. Power BI Refresh

**Manual Refresh:**

- Open Power BI Desktop
- Home → Refresh
- Wait 30-60 seconds for completion

**Scheduled Refresh (Power BI Service):**

- Already configured: Daily at 7:00 AM
- Check dataset settings → Refresh history
- Troubleshoot gateway if failures occur

## Monitoring & Validation

### Check ETL Logs

```bash
# View latest log
tail -n 50 logs/etl_$(date +%Y%m%d)*.log

# Check for errors
grep -i error logs/etl_*.log
```

### Validate Data Quality

```bash
# Run validation script
python scripts/validate_star_schema.py
```

Expected output:

- ✓ No orphaned records
- ✓ Row counts match expectations
- ✓ All referential integrity checks pass

### Check Power BI Service

- Visit: https://app.powerbi.com
- Navigate to workspace
- Check dataset "Last Refresh" timestamp
- Verify no refresh errors

## Troubleshooting

### Issue: Python script fails with ImportError

**Symptom**: `ModuleNotFoundError: No module named 'pandas'`

**Solution**:

```bash
pip install -r scripts/requirements.txt
```

### Issue: Database connection fails

**Symptom**: `sqlalchemy.exc.OperationalError`

**Solution**:

1. Check SQL is running
2. Verify credentials in `.env` file
3. Test connection:
   ```python
   from etl.load import get_engine
   engine = get_engine()
   print("Connection successful!")
   ```

### Issue: Staging tables empty after ETL

**Symptom**: Row counts = 0

**Solution**:

1. Check json files exist in `data/raw/`
2. Verify file permissions (read access)
3. Check reject files in `data/rejects/` for data quality issues
4. Review logs for error messages

### Issue: Power BI refresh fails

**Symptom**: "Data source error" in Power BI Service

**Solution**:

1. Verify on-premises gateway is running
2. Check gateway logs
3. Test data source credentials
4. Re-enter credentials in dataset settings

## File Locations

| Resource          | Path         |
| ----------------- | ------------ |
| json Files         | `data/raw/`  |
| Python Scripts    | `scripts/`   |
| SQL Scripts       | `sql/`       |
| Logs              | `logs/`      |
| Power BI Files    | `reports/`   |
| Documentation     | `docs/`      |
| Jupyter Notebooks | `notebooks/` |

## Database Information

- **Server**: localhost (or your server name)
- **Database**: NoodlesDW
- **Schemas**: Staging, DW
- **Authentication**: Windows or SQL Server

## Key Contacts

- **Data Engineer**: [Your Name]
- **Database Admin**: [DBA Name]
- **Business Owner**: [Stakeholder Name]

## Backup & Recovery

### Database Backup

```sql
BACKUP DATABASE NoodlesDW
TO DISK = 'C:\Backups\NoodlesDW_Full.bak'
WITH FORMAT, INIT, NAME = 'Full Backup of NoodlesDW';
```

### Code Backup

- All code versioned in Git
- Repository: https://github.com/PrateekJoshi21/noodles-analytics
- Branch: main