# Entity Mark – geo-grid heatmap (Next.js + Supabase)

كل قسم يبدأ بمساره الكامل. أنشئ كل ملف بنفس المسار. ملفات SQL في آخر الملف للتشغيل اليدوي فقط.

---

# أولاً: ملفات المشروع

## `package.json`

````json
{
  "name": "geo-grid-app",
  "version": "0.1.0",
  "private": true,
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start"
  },
  "dependencies": {
    "@supabase/ssr": "latest",
    "@supabase/supabase-js": "latest",
    "next": "^15",
    "react": "^19",
    "react-dom": "^19"
  },
  "devDependencies": {
    "@types/google.maps": "latest",
    "@types/node": "^22",
    "@types/react": "^19",
    "@types/react-dom": "^19",
    "typescript": "^5"
  }
}
````

## `tsconfig.json`

````json
{
  "compilerOptions": {
    "target": "ES2020",
    "lib": ["dom", "dom.iterable", "esnext"],
    "allowJs": false,
    "skipLibCheck": true,
    "strict": true,
    "noEmit": true,
    "esModuleInterop": true,
    "module": "esnext",
    "moduleResolution": "bundler",
    "resolveJsonModule": true,
    "isolatedModules": true,
    "jsx": "preserve",
    "incremental": true,
    "plugins": [{ "name": "next" }],
    "paths": { "@/*": ["./*"] }
  },
  "include": ["next-env.d.ts", "**/*.ts", "**/*.tsx", ".next/types/**/*.ts"],
  "exclude": ["node_modules"]
}
````

## `next.config.mjs`

````js
/** @type {import('next').NextConfig} */
const nextConfig = {};
export default nextConfig;
````

## `.gitignore`

````
node_modules
.next
.env.local
.env*.local
.vercel
next-env.d.ts
````

## `.env.example`

````
# Supabase
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=

# Server key: restrict it to "Places API (New)" ONLY
GOOGLE_PLACES_SERVER_KEY=

# Browser key: restrict to "Maps JavaScript API" ONLY + HTTP referrers (your domains)
NEXT_PUBLIC_GOOGLE_MAPS_BROWSER_KEY=
# Create a Map ID in Google Cloud (required for AdvancedMarkerElement); DEMO_MAP_ID works for dev
NEXT_PUBLIC_GOOGLE_MAP_ID=
````

## `README.md`

````md
# geo-grid-app

1. `npm install`
2. انسخ `.env.example` إلى `.env.local` واملأ المفاتيح.
3. في Supabase (SQL Editor) شغّل بالترتيب: `supabase/schema.sql` ثم `supabase/credits.sql` ثم `supabase/trigger.sql`.
4. `npm run dev` ثم افتح http://localhost:3000
5. للنشر: `npx vercel` وأضف نفس المتغيرات في إعدادات المشروع على Vercel.
````

## `app/layout.tsx`

````tsx
import "./globals.css";
import { IBM_Plex_Sans_Arabic } from "next/font/google";

const arabic = IBM_Plex_Sans_Arabic({
  subsets: ["arabic", "latin"],
  weight: ["400", "600"],
  variable: "--font-arabic",
});

export const metadata = {
  title: "خريطة الظهور المحلي",
  description: "اعرف أين يراك عملاؤك على خرائط Google وأين يختفي نشاطك.",
};

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="ar" dir="rtl" className={arabic.variable}>
      <body>{children}</body>
    </html>
  );
}
````

## `app/globals.css`

````css
:root {
  --paper: #f2f5f6;
  --ink: #10222b;
  --muted: #5b6b73;
  --line: #d5dee2;
  --sea: #0b5d6b;
  --sea-dark: #08454f;
  --good: #16a34a;
  --mid: #f59e0b;
  --bad: #dc2626;
}
* { box-sizing: border-box; }
html, body { margin: 0; }
body {
  background: var(--paper);
  color: var(--ink);
  font-family: var(--font-arabic), system-ui, sans-serif;
  line-height: 1.7;
}
main { max-width: 760px; margin: 0 auto; padding: 24px 16px 64px; }
h1 { font-size: 1.7rem; margin: 0 0 8px; line-height: 1.3; }
h2 { font-size: 1.15rem; margin: 28px 0 10px; }
a { color: var(--sea); }
.muted { color: var(--muted); }
.row { display: flex; gap: 10px; flex-wrap: wrap; align-items: center; }
.panel { border: 1px solid var(--line); background: #fff; border-radius: 6px; padding: 16px; margin: 12px 0; }
input, select {
  font: inherit; padding: 10px 12px; border: 1px solid var(--line);
  border-radius: 6px; background: #fff; color: var(--ink); min-width: 0;
}
input:focus-visible, select:focus-visible, button:focus-visible, a:focus-visible {
  outline: 3px solid var(--sea); outline-offset: 2px;
}
.grow { flex: 1 1 220px; }
button, .btn {
  font: inherit; font-weight: 600; cursor: pointer; text-decoration: none;
  background: var(--sea); color: #fff; border: 0; border-radius: 6px; padding: 10px 16px;
  display: inline-block;
}
button:hover, .btn:hover { background: var(--sea-dark); }
button[disabled] { opacity: .55; cursor: not-allowed; }
button.ghost, .btn.ghost { background: transparent; color: var(--sea); border: 1px solid var(--sea); }
.error { color: var(--bad); margin: 8px 0; }
.ok { color: var(--good); margin: 8px 0; }
.pick { display: block; width: 100%; text-align: right; background: #fff; color: var(--ink);
  border: 1px solid var(--line); margin: 6px 0; padding: 10px 12px; }
.pick:hover { background: #eaf3f4; }
.pick.on { border-color: var(--sea); box-shadow: inset 0 0 0 2px var(--sea); }
table { width: 100%; border-collapse: collapse; }
th, td { text-align: right; padding: 8px 6px; border-bottom: 1px solid var(--line); }
````

## `app/page.tsx`

````tsx
import Link from "next/link";

export default function Home() {
  return (
    <main>
      <h1>محلك يظهر في حي ويختفي في حي آخر</h1>
      <p className="muted">
        نمسح خرائط Google حول نشاطك بشبكة من النقاط، ونعرض ترتيبك عند كل نقطة بالألوان.
      </p>
      <div className="row">
        <Link className="btn" href="/login">ابدأ الفحص</Link>
        <Link className="btn ghost" href="/dashboard">لوحة التحكم</Link>
      </div>
    </main>
  );
}
````

## `app/login/page.tsx`

````tsx
"use client";
import { useState } from "react";
import { useRouter } from "next/navigation";
import { createClient } from "@/lib/supabase-browser";

export default function LoginPage() {
  const router = useRouter();
  const [mode, setMode] = useState<"in" | "up">("in");
  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");
  const [msg, setMsg] = useState<string | null>(null);
  const [busy, setBusy] = useState(false);

  async function submit(e: React.FormEvent) {
    e.preventDefault();
    setBusy(true);
    setMsg(null);
    const supabase = createClient();
    const { data, error } =
      mode === "in"
        ? await supabase.auth.signInWithPassword({ email, password })
        : await supabase.auth.signUp({ email, password });
    setBusy(false);
    if (error) return setMsg(error.message);
    if (!data.session) return setMsg("تحقق من بريدك لتأكيد الحساب، ثم سجّل الدخول.");
    router.push("/dashboard");
    router.refresh();
  }

  return (
    <main>
      <h1>{mode === "in" ? "تسجيل الدخول" : "إنشاء حساب"}</h1>
      <form className="panel" onSubmit={submit}>
        <div className="row">
          <input className="grow" type="email" required placeholder="البريد الإلكتروني"
            value={email} onChange={(e) => setEmail(e.target.value)} dir="ltr" />
          <input className="grow" type="password" required minLength={8} placeholder="كلمة المرور (8 أحرف على الأقل)"
            value={password} onChange={(e) => setPassword(e.target.value)} dir="ltr" />
        </div>
        {msg && <p className="error">{msg}</p>}
        <div className="row" style={{ marginTop: 12 }}>
          <button disabled={busy}>{mode === "in" ? "دخول" : "إنشاء الحساب"}</button>
          <button type="button" className="ghost" onClick={() => setMode(mode === "in" ? "up" : "in")}>
            {mode === "in" ? "ليس لدي حساب" : "لدي حساب"}
          </button>
        </div>
      </form>
    </main>
  );
}
````

## `app/dashboard/page.tsx`

````tsx
import { redirect } from "next/navigation";
import Link from "next/link";
import { createClient } from "@/lib/supabase-server";
import RunScanButton from "@/components/RunScanButton";

type Biz = { id: string; name: string; keywords: { id: string; term: string }[] | null };
type ScanRow = {
  id: string;
  status: string;
  visibility_score: number | null;
  businesses: { name: string } | null;
  keywords: { term: string } | null;
};

export default async function Dashboard() {
  const supabase = await createClient();
  const {
    data: { user },
  } = await supabase.auth.getUser();
  if (!user) redirect("/login");

  const { data: profile } = await supabase.from("profiles").select("scan_credits").eq("id", user.id).single();
  const { data: bizRaw } = await supabase
    .from("businesses")
    .select("id, name, keywords(id, term)")
    .order("created_at", { ascending: false });
  const { data: scansRaw } = await supabase
    .from("scans")
    .select("id, status, visibility_score, businesses(name), keywords(term)")
    .order("created_at", { ascending: false })
    .limit(10);

  const businesses = (bizRaw ?? []) as unknown as Biz[];
  const scans = (scansRaw ?? []) as unknown as ScanRow[];

  return (
    <main>
      <h1>لوحة التحكم</h1>
      <p className="muted">رصيد المسح المتبقي: {profile?.scan_credits ?? "—"} نقطة (المسح الواحد = 9 نقاط)</p>

      <div className="row"><Link className="btn" href="/businesses/new">إضافة نشاط</Link></div>

      <h2>أنشطتي</h2>
      {businesses.length === 0 && <p className="muted">لا توجد أنشطة بعد. أضف أول نشاط لتبدأ.</p>}
      {businesses.map((b) => (
        <div className="panel" key={b.id}>
          <strong>{b.name}</strong>
          <div className="row" style={{ marginTop: 8 }}>
            {(b.keywords ?? []).map((k) => (
              <RunScanButton key={k.id} businessId={b.id} keywordId={k.id} term={k.term} />
            ))}
          </div>
        </div>
      ))}

      <h2>آخر عمليات المسح</h2>
      {scans.length === 0 ? (
        <p className="muted">لم تُجرِ أي مسح بعد.</p>
      ) : (
        <table>
          <thead><tr><th>النشاط</th><th>الكلمة</th><th>الظهور</th><th></th></tr></thead>
          <tbody>
            {scans.map((s) => (
              <tr key={s.id}>
                <td>{s.businesses?.name}</td>
                <td>{s.keywords?.term}</td>
                <td>{s.status === "done" ? `${s.visibility_score ?? 0}%` : s.status}</td>
                <td><Link href={`/scans/${s.id}`}>عرض</Link></td>
              </tr>
            ))}
          </tbody>
        </table>
      )}
    </main>
  );
}
````

## `app/businesses/new/page.tsx`

````tsx
"use client";
import { useState } from "react";
import { useRouter } from "next/navigation";

type Result = { placeId: string; name: string; address: string; lat: number; lng: number };

export default function NewBusinessPage() {
  const router = useRouter();
  const [q, setQ] = useState("");
  const [results, setResults] = useState<Result[]>([]);
  const [picked, setPicked] = useState<Result | null>(null);
  const [keyword, setKeyword] = useState("");
  const [busy, setBusy] = useState(false);
  const [err, setErr] = useState<string | null>(null);

  async function search(e: React.FormEvent) {
    e.preventDefault();
    setErr(null);
    setPicked(null);
    setBusy(true);
    const res = await fetch(`/api/places/search?q=${encodeURIComponent(q)}`);
    const json = await res.json();
    setBusy(false);
    if (!res.ok) return setErr(json.error ?? "تعذّر البحث");
    setResults(json.results);
    if (json.results.length === 0) setErr("لا نتائج. جرّب اسم النشاط مع المدينة.");
  }

  async function save() {
    if (!picked) return;
    setErr(null);
    setBusy(true);
    const res = await fetch("/api/businesses", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ ...picked, keyword }),
    });
    const json = await res.json();
    setBusy(false);
    if (!res.ok) return setErr(json.error ?? "تعذّر الحفظ");
    router.push("/dashboard");
    router.refresh();
  }

  return (
    <main>
      <h1>إضافة نشاط</h1>
      <p className="muted">كل عملية بحث تستهلك طلباً واحداً من Places API.</p>

      <form className="panel row" onSubmit={search}>
        <input className="grow" required placeholder="اسم النشاط والمدينة، مثال: مطعم المندي جدة"
          value={q} onChange={(e) => setQ(e.target.value)} />
        <button disabled={busy}>ابحث</button>
      </form>

      {results.map((r) => (
        <button key={r.placeId} type="button" className={`pick ${picked?.placeId === r.placeId ? "on" : ""}`}
          onClick={() => setPicked(r)}>
          <strong>{r.name}</strong>
          <br />
          <span className="muted">{r.address}</span>
        </button>
      ))}

      {picked && (
        <div className="panel">
          <p>الكلمة التي تريد قياس ترتيبك عليها:</p>
          <div className="row">
            <input className="grow" placeholder="مثال: مطعم مندي" value={keyword}
              onChange={(e) => setKeyword(e.target.value)} />
            <button disabled={busy || keyword.trim().length < 2} onClick={save}>حفظ النشاط</button>
          </div>
        </div>
      )}
      {err && <p className="error">{err}</p>}
    </main>
  );
}
````

## `app/scans/[id]/page.tsx`

````tsx
// app/scans/[id]/page.tsx  (Next.js 15: params is a Promise)
import { notFound } from "next/navigation";
import { createClient } from "@/lib/supabase-server";
import ScanMap from "@/components/ScanMap";

export default async function ScanPage({ params }: { params: Promise<{ id: string }> }) {
  const { id } = await params;
  const supabase = await createClient();

  const { data: scan } = await supabase
    .from("scans")
    .select("id, status, avg_rank, visibility_score, businesses(name, lat, lng), keywords(term)")
    .eq("id", id)
    .single();
  if (!scan) notFound();

  const { data: points } = await supabase
    .from("scan_points")
    .select("idx, lat, lng, rank")
    .eq("scan_id", id)
    .order("idx");

  const business = scan.businesses as unknown as { name: string; lat: number; lng: number };
  const keyword = scan.keywords as unknown as { term: string };

  return (
    <main dir="rtl" style={{ maxWidth: 720, margin: "0 auto", padding: 16 }}>
      <h1>{business.name}</h1>
      <p>الكلمة المفتاحية: {keyword.term}</p>
      <p>
        درجة الظهور: {scan.visibility_score ?? "—"}٪ · متوسط الترتيب: {scan.avg_rank ?? "—"}
      </p>
      <ScanMap center={{ lat: business.lat, lng: business.lng }} points={points ?? []} />
    </main>
  );
}
````

## `app/api/scans/route.ts`

````ts
// app/api/scans/route.ts
import { NextResponse } from "next/server";
import { createClient } from "@/lib/supabase-server";
import { generateGrid, clampRadius, MAX_GRID_SIZE } from "@/lib/grid";
import { rankAtPoint } from "@/lib/places";

export const maxDuration = 60;

const GRID_SIZE = 3; // fixed for the MVP
const MAX_POINTS_PER_SCAN = MAX_GRID_SIZE * MAX_GRID_SIZE; // absolute ceiling: 9 requests
const CONCURRENCY = 3;

export async function POST(req: Request) {
  const supabase = await createClient();
  const {
    data: { user },
  } = await supabase.auth.getUser();
  if (!user) return NextResponse.json({ error: "unauthorized" }, { status: 401 });

  const body = await req.json().catch(() => null);
  const businessId = body?.businessId;
  const keywordId = body?.keywordId;
  if (typeof businessId !== "string" || typeof keywordId !== "string") {
    return NextResponse.json({ error: "businessId and keywordId required" }, { status: 400 });
  }
  const radiusM = clampRadius(Number(body?.radiusM ?? 2000));

  // RLS guarantees these belong to the current user
  const { data: business } = await supabase
    .from("businesses")
    .select("id, lat, lng, place_id")
    .eq("id", businessId)
    .single();
  if (!business?.place_id) {
    return NextResponse.json({ error: "business not found or missing place_id" }, { status: 400 });
  }

  const { data: keyword } = await supabase
    .from("keywords")
    .select("id, term")
    .eq("id", keywordId)
    .eq("business_id", businessId)
    .single();
  if (!keyword) return NextResponse.json({ error: "keyword not found" }, { status: 400 });

  const points = generateGrid(business.lat, business.lng, radiusM, GRID_SIZE);
  if (points.length > MAX_POINTS_PER_SCAN) {
    return NextResponse.json({ error: "grid too large" }, { status: 400 });
  }

  // Guard 1: enough credits before starting
  const { data: profile } = await supabase
    .from("profiles")
    .select("scan_credits")
    .eq("id", user.id)
    .single();
  if (!profile || profile.scan_credits < points.length) {
    return NextResponse.json({ error: "insufficient credits" }, { status: 402 });
  }

  // Guard 2: no duplicate scan for the same business within 2 minutes
  const since = new Date(Date.now() - 2 * 60 * 1000).toISOString();
  const { count } = await supabase
    .from("scans")
    .select("id", { count: "exact", head: true })
    .eq("business_id", businessId)
    .eq("status", "running")
    .gte("created_at", since);
  if ((count ?? 0) > 0) {
    return NextResponse.json({ error: "a scan is already running" }, { status: 429 });
  }

  const { data: scan, error: scanErr } = await supabase
    .from("scans")
    .insert({
      business_id: businessId,
      keyword_id: keywordId,
      grid_size: GRID_SIZE,
      radius_m: radiusM,
      status: "running",
    })
    .select("id")
    .single();
  if (scanErr || !scan) {
    return NextResponse.json({ error: "could not create scan" }, { status: 500 });
  }

  type Row = {
    scan_id: string;
    idx: number;
    lat: number;
    lng: number;
    rank: number | null;
    competitors: { place_id: string; rank: number }[];
  };
  const rows: Row[] = [];
  let failedReason = null as string | null;

  // Guard 3: hard stop on the first API/credit error; nothing else is spent
  for (let i = 0; i < points.length && !failedReason; i += CONCURRENCY) {
    const chunk = points.slice(i, i + CONCURRENCY);
    const settled = await Promise.allSettled(
      chunk.map((p) =>
        rankAtPoint({
          keyword: keyword.term,
          lat: p.lat,
          lng: p.lng,
          targetPlaceId: business.place_id as string,
          biasRadiusM: Math.max(500, Math.round(radiusM / 2)),
        })
      )
    );

    let okCount = 0;
    settled.forEach((r, j) => {
      const p = chunk[j];
      if (r.status === "fulfilled") {
        okCount++;
        rows.push({
          scan_id: scan.id,
          idx: p.idx,
          lat: p.lat,
          lng: p.lng,
          rank: r.value.rank,
          competitors: r.value.topIds.map((id, k) => ({ place_id: id, rank: k + 1 })),
        });
      } else {
        failedReason = String(r.reason?.message ?? r.reason).slice(0, 300);
      }
    });

    if (okCount > 0) {
      // Spend credits only for points that were actually fetched
      const { data: spent } = await supabase.rpc("consume_credits", { p_amount: okCount });
      if (!spent) failedReason = failedReason ?? "out of credits";
    }
  }

  if (rows.length > 0) {
    await supabase.from("scan_points").insert(rows);
  }

  const ranked = rows.filter((r) => r.rank !== null).map((r) => r.rank as number);
  const avgRank = ranked.length
    ? Math.round((ranked.reduce((a, b) => a + b, 0) / ranked.length) * 100) / 100
    : null;
  const top3 = rows.filter((r) => r.rank !== null && (r.rank as number) <= 3).length;
  const visibility = rows.length ? Math.round((top3 / points.length) * 10000) / 100 : null;

  await supabase
    .from("scans")
    .update({
      status: failedReason ? "failed" : "done",
      avg_rank: avgRank,
      visibility_score: visibility,
      finished_at: new Date().toISOString(),
    })
    .eq("id", scan.id);

  if (failedReason) {
    return NextResponse.json(
      { scanId: scan.id, error: "scan stopped", detail: failedReason, savedPoints: rows.length },
      { status: 502 }
    );
  }
  return NextResponse.json({ scanId: scan.id, avgRank, visibility });
}
````

## `app/api/businesses/route.ts`

````ts
// app/api/businesses/route.ts
import { NextResponse } from "next/server";
import { createClient } from "@/lib/supabase-server";

const MAX_BUSINESSES_PER_USER = 10; // MVP guard

export async function POST(req: Request) {
  const supabase = await createClient();
  const {
    data: { user },
  } = await supabase.auth.getUser();
  if (!user) return NextResponse.json({ error: "unauthorized" }, { status: 401 });

  const b = await req.json().catch(() => null);
  const placeId = b?.placeId;
  const name = typeof b?.name === "string" ? b.name.trim() : "";
  const lat = Number(b?.lat);
  const lng = Number(b?.lng);
  const keyword = typeof b?.keyword === "string" ? b.keyword.trim() : "";

  if (typeof placeId !== "string" || placeId.length < 5 || placeId.length > 300) {
    return NextResponse.json({ error: "placeId غير صالح" }, { status: 400 });
  }
  if (!name || name.length > 150) return NextResponse.json({ error: "اسم غير صالح" }, { status: 400 });
  if (!(lat >= -90 && lat <= 90 && lng >= -180 && lng <= 180)) {
    return NextResponse.json({ error: "إحداثيات غير صالحة" }, { status: 400 });
  }
  if (keyword && (keyword.length < 2 || keyword.length > 80)) {
    return NextResponse.json({ error: "الكلمة المفتاحية بين 2 و80 حرفاً" }, { status: 400 });
  }

  const { count } = await supabase.from("businesses").select("id", { count: "exact", head: true });
  if ((count ?? 0) >= MAX_BUSINESSES_PER_USER) {
    return NextResponse.json({ error: "وصلت للحد الأقصى من الأنشطة" }, { status: 403 });
  }

  const { data: dup } = await supabase.from("businesses").select("id").eq("place_id", placeId).maybeSingle();
  if (dup) return NextResponse.json({ error: "هذا النشاط مضاف مسبقاً" }, { status: 409 });

  const { data: biz, error } = await supabase
    .from("businesses")
    .insert({ owner_id: user.id, name, place_id: placeId, lat, lng })
    .select("id")
    .single();
  if (error || !biz) return NextResponse.json({ error: "تعذّر حفظ النشاط" }, { status: 500 });

  if (keyword) {
    await supabase.from("keywords").insert({ business_id: biz.id, term: keyword });
  }
  return NextResponse.json({ id: biz.id });
}
````

## `app/api/places/search/route.ts`

````ts
// app/api/places/search/route.ts
// Operation: Places API (New) Text Search with name/address/location fields.
// This bills at a higher tier than the IDs-only scan requests, so it is
// limited to signed-in users, 3+ character queries and 5 results.
import { NextResponse } from "next/server";
import { createClient } from "@/lib/supabase-server";

type Place = {
  id: string;
  displayName?: { text?: string };
  formattedAddress?: string;
  location?: { latitude: number; longitude: number };
};

export async function GET(req: Request) {
  const supabase = await createClient();
  const {
    data: { user },
  } = await supabase.auth.getUser();
  if (!user) return NextResponse.json({ error: "unauthorized" }, { status: 401 });

  const q = (new URL(req.url).searchParams.get("q") ?? "").trim();
  if (q.length < 3 || q.length > 100) {
    return NextResponse.json({ error: "اكتب 3 أحرف على الأقل (واسم المدينة يحسّن النتيجة)" }, { status: 400 });
  }

  const key = process.env.GOOGLE_PLACES_SERVER_KEY;
  if (!key) return NextResponse.json({ error: "server key missing" }, { status: 500 });

  const res = await fetch("https://places.googleapis.com/v1/places:searchText", {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
      "X-Goog-Api-Key": key,
      "X-Goog-FieldMask": "places.id,places.displayName,places.formattedAddress,places.location",
    },
    body: JSON.stringify({ textQuery: q, languageCode: "ar", regionCode: "SA", pageSize: 5 }),
    cache: "no-store",
  });
  if (!res.ok) {
    return NextResponse.json({ error: "تعذّر البحث في خرائط Google" }, { status: 502 });
  }

  const data = (await res.json()) as { places?: Place[] };
  const results = (data.places ?? [])
    .filter((p) => p.id && p.location)
    .map((p) => ({
      placeId: p.id,
      name: p.displayName?.text ?? "",
      address: p.formattedAddress ?? "",
      lat: p.location!.latitude,
      lng: p.location!.longitude,
    }));
  return NextResponse.json({ results });
}
````

## `components/ScanMap.tsx`

````tsx
// components/ScanMap.tsx
"use client";
import { useEffect, useRef } from "react";

type Point = { idx: number; lat: number; lng: number; rank: number | null };
type Props = {
  center: { lat: number; lng: number };
  points: Point[];
};

let mapsLoader: Promise<void> | null = null;
function loadGoogleMaps(): Promise<void> {
  if (typeof window === "undefined") return Promise.resolve();
  if ((window as unknown as { google?: typeof google }).google?.maps?.importLibrary) return Promise.resolve();
  if (mapsLoader) return mapsLoader;
  mapsLoader = new Promise((resolve, reject) => {
    const s = document.createElement("script");
    s.src =
      "https://maps.googleapis.com/maps/api/js" +
      `?key=${process.env.NEXT_PUBLIC_GOOGLE_MAPS_BROWSER_KEY}` +
      "&v=weekly&language=ar&region=SA&loading=async";
    s.async = true;
    s.onload = () => resolve();
    s.onerror = () => reject(new Error("Failed to load Google Maps"));
    document.head.appendChild(s);
  });
  return mapsLoader;
}

function colorFor(rank: number | null) {
  if (rank === null) return "#6b7280"; // not found
  if (rank <= 3) return "#16a34a"; // green
  if (rank <= 10) return "#f59e0b"; // amber
  return "#dc2626"; // red
}

function pinEl(rank: number | null) {
  const d = document.createElement("div");
  d.textContent = rank === null ? "20+" : String(rank);
  Object.assign(d.style, {
    width: "38px",
    height: "38px",
    borderRadius: "50%",
    display: "flex",
    alignItems: "center",
    justifyContent: "center",
    fontWeight: "700",
    fontSize: "13px",
    color: "#fff",
    background: colorFor(rank),
    border: "2px solid #fff",
    boxShadow: "0 1px 4px rgba(0,0,0,.4)",
  });
  return d;
}

export default function ScanMap({ center, points }: Props) {
  const ref = useRef<HTMLDivElement>(null);

  useEffect(() => {
    let cancelled = false;
    const markers: google.maps.marker.AdvancedMarkerElement[] = [];

    (async () => {
      await loadGoogleMaps();
      if (cancelled || !ref.current) return;

      const { Map: GMap } = (await google.maps.importLibrary("maps")) as google.maps.MapsLibrary;
      const { AdvancedMarkerElement } = (await google.maps.importLibrary(
        "marker"
      )) as google.maps.MarkerLibrary;
      if (cancelled || !ref.current) return;

      const map = new GMap(ref.current, {
        center,
        zoom: 14,
        mapId: process.env.NEXT_PUBLIC_GOOGLE_MAP_ID || "DEMO_MAP_ID",
        disableDefaultUI: true,
        zoomControl: true,
      });

      const bounds = new google.maps.LatLngBounds();
      points.forEach((p) => {
        const pos = { lat: p.lat, lng: p.lng };
        bounds.extend(pos);
        markers.push(new AdvancedMarkerElement({ map, position: pos, content: pinEl(p.rank) }));
      });
      if (!bounds.isEmpty()) map.fitBounds(bounds, 60);
    })().catch(console.error);

    return () => {
      cancelled = true;
      markers.forEach((m) => (m.map = null));
    };
  }, [center.lat, center.lng, points]);

  return <div ref={ref} style={{ width: "100%", height: 420, borderRadius: 12 }} />;
}
````

## `components/RunScanButton.tsx`

````tsx
"use client";
import { useState } from "react";
import { useRouter } from "next/navigation";

export default function RunScanButton({ businessId, keywordId, term }: { businessId: string; keywordId: string; term: string }) {
  const router = useRouter();
  const [busy, setBusy] = useState(false);
  const [err, setErr] = useState<string | null>(null);

  async function run() {
    if (!confirm(`سيُنفَّذ مسح «${term}»: 9 طلبات إلى Places API وخصم 9 نقاط من رصيدك. متابعة؟`)) return;
    setBusy(true);
    setErr(null);
    const res = await fetch("/api/scans", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ businessId, keywordId, radiusM: 2000 }),
    });
    const json = await res.json();
    setBusy(false);
    if (!res.ok) {
      setErr(json.detail ? `${json.error}: ${json.detail}` : json.error ?? "فشل المسح");
      return;
    }
    router.push(`/scans/${json.scanId}`);
  }

  return (
    <span>
      <button disabled={busy} onClick={run}>{busy ? "جارٍ المسح…" : `امسح «${term}»`}</button>
      {err && <span className="error"> {err}</span>}
    </span>
  );
}
````

## `lib/grid.ts`

````ts
// lib/grid.ts
export type GridPoint = { idx: number; lat: number; lng: number };

// Hard caps for the MVP (protect your Google bill)
export const MAX_GRID_SIZE = 3; // 3x3 = 9 points
export const MIN_RADIUS_M = 500;
export const MAX_RADIUS_M = 5000;

export function clampRadius(radiusM: number): number {
  const r = Number.isFinite(radiusM) ? Math.round(radiusM) : 2000;
  return Math.min(MAX_RADIUS_M, Math.max(MIN_RADIUS_M, r));
}

const round6 = (n: number) => Math.round(n * 1e6) / 1e6;

/**
 * Square grid centered on the business.
 * radiusM = distance from the center to the edge points.
 * Row 0 is the north edge, col 0 is the west edge.
 */
export function generateGrid(
  centerLat: number,
  centerLng: number,
  radiusM: number,
  size = 3
): GridPoint[] {
  const n = Math.min(Math.max(Math.floor(size), 1), MAX_GRID_SIZE);
  const r = clampRadius(radiusM);

  const dLat = r / 111_320; // degrees per meter (latitude)
  const dLng = r / (111_320 * Math.cos((centerLat * Math.PI) / 180));

  const points: GridPoint[] = [];
  let idx = 0;
  for (let row = 0; row < n; row++) {
    for (let col = 0; col < n; col++) {
      const fy = n === 1 ? 0 : (row / (n - 1)) * 2 - 1; // -1 (north) .. 1 (south)
      const fx = n === 1 ? 0 : (col / (n - 1)) * 2 - 1; // -1 (west) .. 1 (east)
      points.push({
        idx: idx++,
        lat: round6(centerLat - fy * dLat),
        lng: round6(centerLng + fx * dLng),
      });
    }
  }
  return points;
}
````

## `lib/places.ts`

````ts
// lib/places.ts  (server-side only)
const ENDPOINT = "https://places.googleapis.com/v1/places:searchText";

export class PlacesError extends Error {
  constructor(public status: number, message: string) {
    super(message);
  }
}

export type PointResult = {
  rank: number | null; // null = not in the top 20 results
  topIds: string[]; // top 3 place IDs (IDs only are safe to store)
};

export async function rankAtPoint(opts: {
  keyword: string;
  lat: number;
  lng: number;
  targetPlaceId: string;
  biasRadiusM?: number;
  languageCode?: string;
  regionCode?: string;
}): Promise<PointResult> {
  const key = process.env.GOOGLE_PLACES_SERVER_KEY;
  if (!key) throw new Error("Missing GOOGLE_PLACES_SERVER_KEY");

  const ctrl = new AbortController();
  const timer = setTimeout(() => ctrl.abort(), 8000);

  try {
    const res = await fetch(ENDPOINT, {
      method: "POST",
      headers: {
        "Content-Type": "application/json",
        "X-Goog-Api-Key": key,
        // IDs only: smallest field mask, nothing else is requested or stored
        "X-Goog-FieldMask": "places.id",
      },
      body: JSON.stringify({
        textQuery: opts.keyword,
        languageCode: opts.languageCode ?? "ar",
        regionCode: opts.regionCode ?? "SA",
        pageSize: 20,
        locationBias: {
          circle: {
            center: { latitude: opts.lat, longitude: opts.lng },
            radius: Math.min(opts.biasRadiusM ?? 1000, 50000),
          },
        },
      }),
      signal: ctrl.signal,
      cache: "no-store",
    });

    if (!res.ok) throw new PlacesError(res.status, await res.text());

    const data = (await res.json()) as { places?: { id: string }[] };
    const ids = (data.places ?? []).map((p) => p.id);
    const i = ids.indexOf(opts.targetPlaceId);
    return { rank: i === -1 ? null : i + 1, topIds: ids.slice(0, 3) };
  } finally {
    clearTimeout(timer);
  }
}
````

## `lib/supabase-server.ts`

````ts
// lib/supabase-server.ts
import { createServerClient } from "@supabase/ssr";
import { cookies } from "next/headers";

export async function createClient() {
  const cookieStore = await cookies();
  return createServerClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!,
    {
      cookies: {
        getAll() {
          return cookieStore.getAll();
        },
        setAll(list) {
          try {
            list.forEach(({ name, value, options }) =>
              cookieStore.set(name, value, options)
            );
          } catch {
            /* called from a Server Component: safe to ignore */
          }
        },
      },
    }
  );
}
````

## `lib/supabase-browser.ts`

````ts
// lib/supabase-browser.ts
import { createBrowserClient } from "@supabase/ssr";

export function createClient() {
  return createBrowserClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!
  );
}
````

---
# ثانياً: ملفات SQL (تُشغَّل يدوياً في Supabase SQL Editor بهذا الترتيب – لا تُنشر على Vercel)

## `supabase/schema.sql`

````sql
-- Geo-Grid Heatmap + GEO tracker: initial Supabase schema
-- Run in Supabase SQL editor. All tables use RLS (owner-only).

create extension if not exists "pgcrypto";

-- 1) Profiles (1:1 with auth.users)
create table profiles (
  id uuid primary key references auth.users on delete cascade,
  full_name text,
  role text not null default 'owner' check (role in ('owner','agency')),
  plan text not null default 'free' check (plan in ('free','starter','pro','agency')),
  scan_credits int not null default 10,        -- monthly grid-point budget guard
  created_at timestamptz not null default now()
);

-- 2) Businesses (a tracked listing)
create table businesses (
  id uuid primary key default gen_random_uuid(),
  owner_id uuid not null references profiles(id) on delete cascade,
  name text not null,
  place_id text,                               -- Google place_id (cacheable)
  lat double precision not null,
  lng double precision not null,
  category text,
  website text,
  client_label text,                           -- agency use: which client
  created_at timestamptz not null default now()
);
create index on businesses(owner_id);

-- 3) Keywords per business
create table keywords (
  id uuid primary key default gen_random_uuid(),
  business_id uuid not null references businesses(id) on delete cascade,
  term text not null,                          -- e.g. "مطعم مندي"
  language text not null default 'ar',
  active boolean not null default true,
  unique (business_id, term)
);

-- 4) Scans (one run = one keyword over one grid)
create table scans (
  id uuid primary key default gen_random_uuid(),
  business_id uuid not null references businesses(id) on delete cascade,
  keyword_id uuid not null references keywords(id) on delete cascade,
  grid_size int not null default 3 check (grid_size in (3,5,7)),
  radius_m int not null default 2000,
  status text not null default 'queued' check (status in ('queued','running','done','failed')),
  avg_rank numeric(5,2),
  visibility_score numeric(5,2),               -- % of points ranked in top 3
  source text not null default 'places_api',
  created_at timestamptz not null default now(),
  finished_at timestamptz
);
create index on scans(business_id, created_at desc);

-- 5) Grid points (rank at each coordinate)
create table scan_points (
  id bigserial primary key,
  scan_id uuid not null references scans(id) on delete cascade,
  idx int not null,                            -- position in grid
  lat double precision not null,
  lng double precision not null,
  rank int,                                    -- null = not found in top 20
  competitors jsonb                            -- [{place_id, rank}] (ids only)
);
create index on scan_points(scan_id);

-- 6) GEO checks: is the business mentioned in AI answers?
create table ai_checks (
  id uuid primary key default gen_random_uuid(),
  business_id uuid not null references businesses(id) on delete cascade,
  engine text not null,                        -- 'chatgpt' | 'gemini' | 'perplexity'
  prompt text not null,                        -- e.g. "أفضل مطعم مندي في جدة"
  mentioned boolean not null default false,
  mention_position int,
  excerpt text,
  created_at timestamptz not null default now()
);
create index on ai_checks(business_id, created_at desc);

-- 7) Review reply drafts (copy-paste mode, no GBP API)
create table review_drafts (
  id uuid primary key default gen_random_uuid(),
  business_id uuid not null references businesses(id) on delete cascade,
  rating int check (rating between 1 and 5),
  review_text text not null,
  draft_reply text,
  tone text default 'khaleeji',
  created_at timestamptz not null default now()
);

-- 8) Shareable reports
create table reports (
  id uuid primary key default gen_random_uuid(),
  business_id uuid not null references businesses(id) on delete cascade,
  scan_id uuid references scans(id) on delete set null,
  share_token text unique not null default encode(gen_random_bytes(12),'hex'),
  pdf_path text,
  created_at timestamptz not null default now()
);

-- 9) Outreach leads (your own pipeline)
create table leads (
  id uuid primary key default gen_random_uuid(),
  owner_id uuid not null references profiles(id) on delete cascade,
  business_name text not null,
  phone text,
  city text,
  status text not null default 'new'
    check (status in ('new','sent','replied','trial','paid','lost')),
  heatmap_report_id uuid references reports(id) on delete set null,
  notes text,
  created_at timestamptz not null default now()
);

-- RLS: owner-only access
alter table profiles enable row level security;
alter table businesses enable row level security;
alter table keywords enable row level security;
alter table scans enable row level security;
alter table scan_points enable row level security;
alter table ai_checks enable row level security;
alter table review_drafts enable row level security;
alter table reports enable row level security;
alter table leads enable row level security;

create policy "own profile" on profiles for all using (id = auth.uid());
create policy "own businesses" on businesses for all using (owner_id = auth.uid());
create policy "own leads" on leads for all using (owner_id = auth.uid());

create policy "own keywords" on keywords for all using (
  business_id in (select id from businesses where owner_id = auth.uid()));
create policy "own scans" on scans for all using (
  business_id in (select id from businesses where owner_id = auth.uid()));
create policy "own scan_points" on scan_points for all using (
  scan_id in (select s.id from scans s join businesses b on b.id = s.business_id
              where b.owner_id = auth.uid()));
create policy "own ai_checks" on ai_checks for all using (
  business_id in (select id from businesses where owner_id = auth.uid()));
create policy "own review_drafts" on review_drafts for all using (
  business_id in (select id from businesses where owner_id = auth.uid()));
create policy "own reports" on reports for all using (
  business_id in (select id from businesses where owner_id = auth.uid()));

-- Public report view by token: serve via a server route using the service role,
-- not via an open RLS policy.
````

## `supabase/credits.sql`

````sql
-- supabase/credits.sql : run once in the Supabase SQL editor
-- Atomic credit spending (1 credit = 1 grid point). No refund function is
-- exposed, so users cannot grant themselves credits.
create or replace function consume_credits(p_amount int)
returns boolean
language plpgsql
security definer
set search_path = public
as $$
begin
  if p_amount <= 0 or p_amount > 25 then
    return false;
  end if;

  update profiles
     set scan_credits = scan_credits - p_amount
   where id = auth.uid()
     and scan_credits >= p_amount;

  return found;
end;
$$;

revoke all on function consume_credits(int) from public, anon;
grant execute on function consume_credits(int) to authenticated;
````

## `supabase/trigger.sql`

````sql
-- supabase/trigger.sql : run AFTER schema.sql
-- Creates a profile row (with default scan credits) for every new user.
create or replace function public.handle_new_user()
returns trigger
language plpgsql
security definer
set search_path = public
as $$
begin
  insert into public.profiles (id, full_name)
  values (new.id, new.raw_user_meta_data ->> 'full_name')
  on conflict (id) do nothing;
  return new;
end;
$$;

drop trigger if exists on_auth_user_created on auth.users;
create trigger on_auth_user_created
  after insert on auth.users
  for each row execute function public.handle_new_user();
````
