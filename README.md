# Wic-Demo-System-V2

cd /workspaces/Wic-Demo-System-V2/wic_clearance && source .venv/bin/activate && mkdir -p instance && grep -q "^DATABASE_URL=" .env && sed -i 's|^DATABASE_URL=.*|DATABASE_URL=sqlite:////workspaces/Wic-Demo-System-V2/wic_clearance/instance/wic.db|' .env || echo "DATABASE_URL=sqlite:////workspaces/Wic-Demo-System-V2/wic_clearance/instance/wic.db" >> .env && python run.py
