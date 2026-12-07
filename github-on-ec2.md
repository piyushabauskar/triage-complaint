On GitHub (logged in as your own user): New repository, name triage-complaint, Public, tick Add a README file, Create repository.
Create a token: profile picture > Settings > Developer settings > Personal access tokens > Tokens (classic) > Generate new token (classic). Note triageops-lab, expiration 7 days, scope tick repo, Generate token. Copy it once. Do not paste it in chat, in a file, or on screen.

git config --global user.name "Piyusha Bauskar"
git config --global user.email "piyushabauskar19@gmail.com"
git config --global init.defaultBranch main
git config --global credential.helper 'cache --timeout=36000'

cd ~
git clone https://github.com/piyushabauskar/triage-complaint.git
cd ~/triage-complaint && ls

cd ~/triageops
git checkout -b service

mkdir -p app ai_stub scripts
touch app/**init**.py ai_stub/**init**.py

cat > .gitignore <<'EOF'
.venv/
**pycache**/
_.pyc
.env
_.log
EOF

cat > requirements.txt <<'EOF'
fastapi==0.115.0
uvicorn[standard]==0.30.6
pydantic==2.9.2
pydantic-settings==2.5.2
httpx==0.27.2
EOF

cat > app/models.py <<'EOF'
"""The contract: what our service accepts and what it is allowed to return."""
from enum import Enum

from pydantic import BaseModel, ConfigDict, Field

class Category(str, Enum):
payments = "payments"
delivery = "delivery"
restaurant = "restaurant"
refund = "refund"
unknown = "unknown"

class Team(str, Enum):
payments = "payments"
delivery_ops = "delivery_ops"
restaurant_support = "restaurant_support"
refunds = "refunds"
human_review = "human_review"

class ComplaintIn(BaseModel):
"""What the food app sends us."""
model_config = ConfigDict(extra="forbid")

    complaint: str = Field(min_length=5, max_length=2000)
    order_id: str | None = None

class TriageResult(BaseModel):
"""What we demand from the AI, and the core of what we promise back."""
model_config = ConfigDict(extra="forbid")

    category: Category
    priority: int = Field(ge=1, le=4)
    team: Team

class TriageResponse(TriageResult):
"""What the food app receives: the result, plus who decided it."""
decided_by: str
EOF

cat > scripts/contract_check.py <<'EOF'
"""Gate 1 check: the contract accepts good data and rejects bad data."""
from pydantic import ValidationError

from app.models import ComplaintIn, TriageResult

good_ai = {"category": "payments", "priority": 4, "team": "payments"}
bad_ai = {"category": "payment", "priority": "High", "team": "payment team"}

print("Good AI answer ->", TriageResult.model_validate(good_ai))

for name, model, data in [
("Bad AI answer ", TriageResult, bad_ai),
("Bad request ", ComplaintIn, {"complaint": "hi", "coupon": "FREE100"}),
]:
try:
model.model_validate(data)
except ValidationError as error:
print(f"{name} -> REJECTED, {error.error_count()} problems:")
for problem in error.errors():
print(" ", problem["loc"], "-", problem["msg"])
EOF

python3.11 -m venv .venv
source .venv/bin/activate
pip install -q --upgrade pip
pip install -q -r requirements.txt
python -m scripts.contract_check
