# Create the project directory and files
import os, textwrap, json
from datetime import datetime

base_dir = "/mnt/data/features-and-functionalities"
os.makedirs(base_dir, exist_ok=True)

# 1) Write README.md with detailed features & functionalities
readme_path = os.path.join(base_dir, "README.md")
readme_md = """# Airbnb Clone — Backend Features & Functionalities

This document enumerates the key features and backend capabilities required for an **Airbnb Clone**.  
It is structured as a checklist you can track as you implement each module.

---

## 1) User Accounts & Authentication
- [ ] **Sign up / Sign in / Sign out** via email & password
- [ ] **Password hashing** (e.g., bcrypt/argon2)
- [ ] **Session & Token auth** (JWT access/refresh, CSRF where relevant)
- [ ] **Password reset & email verification**
- [ ] **OAuth (optional)**: Google, Apple, etc.
- [ ] **Role-based access control (RBAC)** (guest, host, admin)

## 2) Users Profile & Identity
- [ ] **Profile CRUD**: name, bio, avatar, phone, government ID (KYC-ready)
- [ ] **Verification status** (email, phone, ID)
- [ ] **Trust & safety flags** (suspension, strikes)

## 3) Property (Listing) Management
- [ ] **Create/Read/Update/Delete** listings
- [ ] **Listing metadata**: title, description, property type, room type, capacity, amenities, house rules
- [ ] **Location**: address fields, lat/long, geocoding hooks
- [ ] **Photos & media management**
- [ ] **Availability calendar & seasonal pricing**
- [ ] **Fees & taxes**: cleaning fee, service fee, local taxes
- [ ] **Listing state**: draft, active, paused, delisted
- [ ] **Compliance fields**: license/registration number, host requirements

## 4) Search, Discovery & Filters
- [ ] **Full-text search** (title, description, location)
- [ ] **Filters**: price range, date range, capacity, amenities, property type
- [ ] **Sorting**: price, rating, relevance, distance
- [ ] **Map-based search** (bounding box / radius)

## 5) Booking System
- [ ] **Quote & availability check** (conflict detection)
- [ ] **Instant Book vs. Request to Book** flow
- [ ] **Hold/Pre-authorization** (optional) before host acceptance
- [ ] **Booking CRUD** (guest, host, admin permissions)
- [ ] **Booking states**: pending, accepted, declined, canceled, completed, no-show
- [ ] **Cancellation policies** & refund rules
- [ ] **iCal export/import** (optional)
- [ ] **Overbooking prevention**

## 6) Payments & Payouts
- [ ] **Payment provider integration** (Stripe/Paystack/Flutterwave, etc.)
- [ ] **Card tokenization & PCI compliance via provider**
- [ ] **Split payments**: guest pays; host payout after check-in
- [ ] **Security deposit handling**
- [ ] **Currency handling & exchange rates**
- [ ] **Refunds & chargebacks webhook handling**
- [ ] **Invoices & receipts**

## 7) Reviews & Ratings
- [ ] **Two-sided reviews** (guest ↔ host)
- [ ] **Rating aggregation** per listing and per user
- [ ] **Review moderation** & reporting

## 8) Messaging & Notifications
- [ ] **Guest–host messaging** (conversation threads)
- [ ] **Push/email/SMS notifications** for key events
- [ ] **Message attachments** (images only, optional)
- [ ] **Read receipts** (optional)

## 9) Wishlists & Saved Items
- [ ] **Save/unsave** listings to collections
- [ ] **Shareable wishlists** (optional)

## 10) Admin Console
- [ ] **User management**
- [ ] **Listing moderation** (flagged content, delisting)
- [ ] **Dispute support** (cancellations, refunds)
- [ ] **Financial reports** (payouts, revenue, fees)
- [ ] **Content & policy management**

## 11) Compliance, Security & Reliability
- [ ] **Audit logs** (admin actions, sensitive operations)
- [ ] **Rate limiting / throttling**
- [ ] **Input validation & sanitization**
- [ ] **GDPR/CCPA-friendly data handling** (data export/delete)
- [ ] **Observability**: logging, tracing, metrics, health checks
- [ ] **Backups & disaster recovery plan**
- [ ] **Secrets management** (env vars, vault)

## 12) Internationalization & Localization (Optional)
- [ ] **Multi-language** metadata support
- [ ] **Local timezone & date formatting**
- [ ] **Local tax/VAT rules**

## 13) Developer Experience
- [ ] **OpenAPI/Swagger** docs
- [ ] **Postman collection** & example requests
- [ ] **Seed data & fixtures**
- [ ] **CI tests** (unit/integration/e2e)
- [ ] **Staging environment parity**

---

## Suggested Data Model (High-Level)
**Users**, **Listings**, **ListingPhotos**, **Calendars/Availability**, **Bookings**, **Payments/Transactions**, **Payouts**, **Reviews**, **Messages**, **Wishlists**, **Notifications**, **AuditLogs**.

---

## Core API Endpoints (Illustrative)
- `/auth/*` – login, logout, refresh, password reset
- `/users` – profile CRUD, verification
- `/listings` – CRUD, photos, availability, pricing
- `/search` – discovery with filters
- `/bookings` – quote, create, update state, cancel
- `/payments` – charge, refund, webhooks
- `/payouts` – host payouts
- `/reviews` – leave/read reviews
- `/messages` – threads & messages
- `/wishlists` – collections
- `/admin/*` – moderation, reports

---

### Files in this folder
- `README.md` — this checklist of backend features
- `airbnb-backend-features.drawio` — a Draw.io diagram of modules & flows
- `airbnb-backend-features.png` — a PNG export of the same diagram

> **Tip:** You can open the `.drawio` file at https://app.diagrams.net/ and export as PNG/SVG/PDF if you want different formats.

"""

with open(readme_path, "w", encoding="utf-8") as f:
    f.write(readme_md)

# 2) Create a simple Draw.io diagram (XML format)
drawio_path = os.path.join(base_dir, "airbnb-backend-features.drawio")
drawio_xml = """<mxfile host="app.diagrams.net" modified="{date}" agent="Mozilla/5.0" version="24.7.5">
  <diagram id="backend_features" name="Airbnb Backend Features">
    <mxGraphModel dx="1818" dy="923" grid="1" gridSize="10" guides="1" tooltips="1" connect="1" arrows="1" fold="1" page="1" pageScale="1" pageWidth="1654" pageHeight="1169" math="0" shadow="0">
      <root>
        <mxCell id="0"/>
        <mxCell id="1" parent="0"/>
        
        <!-- Modules -->
        <mxCell id="auth" value="Auth &amp; RBAC" style="rounded=1;whiteSpace=wrap;html=1;fillColor=#dae8fc;strokeColor=#6c8ebf;" vertex="1" parent="1">
          <mxGeometry x="70" y="80" width="180" height="80" as="geometry"/>
        </mxCell>
        <mxCell id="users" value="Users Service" style="rounded=1;whiteSpace=wrap;html=1;fillColor=#ffe6cc;strokeColor=#d79b00;" vertex="1" parent="1">
          <mxGeometry x="300" y="80" width="180" height="80" as="geometry"/>
        </mxCell>
        <mxCell id="listings" value="Listings Service" style="rounded=1;whiteSpace=wrap;html=1;fillColor=#d5e8d4;strokeColor=#82b366;" vertex="1" parent="1">
          <mxGeometry x="530" y="80" width="200" height="80" as="geometry"/>
        </mxCell>
        <mxCell id="search" value="Search / Filters" style="rounded=1;whiteSpace=wrap;html=1;fillColor=#f8cecc;strokeColor=#b85450;" vertex="1" parent="1">
          <mxGeometry x="770" y="80" width="200" height="80" as="geometry"/>
        </mxCell>

        <mxCell id="bookings" value="Bookings Service" style="rounded=1;whiteSpace=wrap;html=1;fillColor=#e1d5e7;strokeColor=#9673a6;" vertex="1" parent="1">
          <mxGeometry x="200" y="220" width="200" height="80" as="geometry"/>
        </mxCell>
        <mxCell id="payments" value="Payments &amp; Payouts" style="rounded=1;whiteSpace=wrap;html=1;fillColor=#fff2cc;strokeColor=#d6b656;" vertex="1" parent="1">
          <mxGeometry x="440" y="220" width="200" height="80" as="geometry"/>
        </mxCell>
        <mxCell id="reviews" value="Reviews &amp; Ratings" style="rounded=1;whiteSpace=wrap;html=1;fillColor=#cdeb8b;strokeColor=#9acd32;" vertex="1" parent="1">
          <mxGeometry x="680" y="220" width="200" height="80" as="geometry"/>
        </mxCell>

        <mxCell id="messages" value="Messaging &amp; Notifications" style="rounded=1;whiteSpace=wrap;html=1;fillColor=#ffd2d2;strokeColor=#cc0000;" vertex="1" parent="1">
          <mxGeometry x="280" y="360" width="260" height="80" as="geometry"/>
        </mxCell>
        <mxCell id="wishlists" value="Wishlists" style="rounded=1;whiteSpace=wrap;html=1;fillColor=#e6e6e6;strokeColor=#666666;" vertex="1" parent="1">
          <mxGeometry x="580" y="360" width="140" height="80" as="geometry"/>
        </mxCell>
        <mxCell id="admin" value="Admin Console" style="rounded=1;whiteSpace=wrap;html=1;fillColor=#cfe2f3;strokeColor=#3d85c6;" vertex="1" parent="1">
          <mxGeometry x="760" y="360" width="160" height="80" as="geometry"/>
        </mxCell>

        <!-- Data Stores -->
        <mxCell id="db" value="Relational DB (Users, Listings, Bookings, Payments, Reviews, Messages, Wishlists, AuditLogs)" style="shape=process;whiteSpace=wrap;html=1;fillColor=#ffffff;strokeColor=#000000;" vertex="1" parent="1">
          <mxGeometry x="200" y="500" width="720" height="90" as="geometry"/>
        </mxCell>

        <!-- Edges -->
        <mxCell id="edge1" edge="1" parent="1" source="auth" target="users"><mxGeometry relative="1" as="geometry"/></mxCell>
        <mxCell id="edge2" edge="1" parent="1" source="auth" target="listings"><mxGeometry relative="1" as="geometry"/></mxCell>
        <mxCell id="edge3" edge="1" parent="1" source="users" target="bookings"><mxGeometry relative="1" as="geometry"/></mxCell>
        <mxCell id="edge4" edge="1" parent="1" source="listings" target="bookings"><mxGeometry relative="1" as="geometry"/></mxCell>
        <mxCell id="edge5" edge="1" parent="1" source="bookings" target="payments"><mxGeometry relative="1" as="geometry"/></mxCell>
        <mxCell id="edge6" edge="1" parent="1" source="bookings" target="reviews"><mxGeometry relative="1" as="geometry"/></mxCell>
        <mxCell id="edge7" edge="1" parent="1" source="users" target="messages"><mxGeometry relative="1" as="geometry"/></mxCell>
        <mxCell id="edge8" edge="1" parent="1" source="listings" target="search"><mxGeometry relative="1" as="geometry"/></mxCell>
        <mxCell id="edge9" edge="1" parent="1" source="messages" target="wishlists"><mxGeometry relative="1" as="geometry"/></mxCell>
        <mxCell id="edge10" edge="1" parent="1" source="admin" target="db"><mxGeometry relative="1" as="geometry"/></mxCell>
        <mxCell id="edge11" edge="1" parent="1" source="bookings" target="db"><mxGeometry relative="1" as="geometry"/></mxCell>
        <mxCell id="edge12" edge="1" parent="1" source="payments" target="db"><mxGeometry relative="1" as="geometry"/></mxCell>
        <mxCell id="edge13" edge="1" parent="1" source="reviews" target="db"><mxGeometry relative="1" as="geometry"/></mxCell>
        <mxCell id="edge14" edge="1" parent="1" source="users" target="db"><mxGeometry relative="1" as="geometry"/></mxCell>
        <mxCell id="edge15" edge="1" parent="1" source="listings" target="db"><mxGeometry relative="1" as="geometry"/></mxCell>
        <mxCell id="edge16" edge="1" parent="1" source="messages" target="db"><mxGeometry relative="1" as="geometry"/></mxCell>
        <mxCell id="edge17" edge="1" parent="1" source="wishlists" target="db"><mxGeometry relative="1" as="geometry"/></mxCell>

      </root>
    </mxGraphModel>
  </diagram>
</mxfile>
""".format(date=datetime.utcnow().isoformat())

with open(drawio_path, "w", encoding="utf-8") as f:
    f.write(drawio_xml)

# 3) Create a PNG of the diagram (matplotlib rendering for convenience)
# (While the .drawio is the source of truth, we also generate a PNG for quick use)
import matplotlib.pyplot as plt

png_path = os.path.join(base_dir, "airbnb-backend-features.png")

plt.figure(figsize=(12, 7))
plt.axis("off")

# Simple block positions
blocks = {
    "Auth & RBAC": (0.1, 0.8),
    "Users Service": (0.35, 0.8),
    "Listings Service": (0.6, 0.8),
    "Search / Filters": (0.85, 0.8),
    "Bookings Service": (0.25, 0.6),
    "Payments & Payouts": (0.5, 0.6),
    "Reviews & Ratings": (0.75, 0.6),
    "Messaging & Notifications": (0.35, 0.4),
    "Wishlists": (0.6, 0.4),
    "Admin Console": (0.82, 0.4),
}

def draw_box(text, x, y, w=0.18, h=0.09):
    plt.gca().add_patch(plt.Rectangle((x - w/2, y - h/2), w, h, fill=False))
    plt.text(x, y, text, ha="center", va="center", wrap=True, fontsize=9)

# Draw blocks
for label, (x, y) in blocks.items():
    draw_box(label, x, y)

# Draw DB
plt.gca().add_patch(plt.Rectangle((0.25, 0.15), 0.55, 0.1, fill=False))
plt.text(0.525, 0.20, "Relational DB (Users, Listings, Bookings, Payments, Reviews, Messages, Wishlists, AuditLogs)",
         ha="center", va="center", wrap=True, fontsize=8)

# Simple arrows (subset)
def arrow(a, b):
    x1, y1 = blocks[a]
    x2, y2 = blocks[b]
    plt.annotate("", xy=(x2, y2), xytext=(x1, y1),
                 arrowprops=dict(arrowstyle="->", lw=1))

arrow("Auth & RBAC", "Users Service")
arrow("Auth & RBAC", "Listings Service")
arrow("Users Service", "Bookings Service")
arrow("Listings Service", "Bookings Service")
arrow("Bookings Service", "Payments & Payouts")
arrow("Bookings Service", "Reviews & Ratings")
arrow("Users Service", "Messaging & Notifications")
arrow("Listings Service", "Search / Filters")
arrow("Messaging & Notifications", "Wishlists")

plt.tight_layout()
plt.savefig(png_path, dpi=200, bbox_inches="tight")
png_path, readme_path, drawio_path
