<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Smart Desk Pro — Multi-Tenant SaaS Platform</title>
  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Inter Font -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
  <!-- React 18 & ReactDOM 18 UMD -->
  <script crossorigin src="https://unpkg.com/react@18/umd/react.production.min.js"></script>
  <script crossorigin src="https://unpkg.com/react-dom@18/umd/react-dom.production.min.js"></script>
  <!-- Babel Standalone -->
  <script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>
  <style>
    body {
      font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
    }
    .backdrop-blur-xs {
      backdrop-filter: blur(4px);
    }
    .shadow-2xs {
      box-shadow: 0 1px 2px 0 rgba(15, 23, 42, 0.03);
    }
    .shadow-xs {
      box-shadow: 0 1px 3px 0 rgba(15, 23, 42, 0.06), 0 1px 2px -1px rgba(15, 23, 42, 0.04);
    }
  </style>
</head>
<body class="bg-slate-50 text-slate-900 antialiased">
  <div id="root"></div>

  <script type="text/babel">
    const { useState, useEffect, useMemo, useCallback } = React;

    // ------------------------------------------------------------------------
    // INLINE SVG ICON SYSTEM (100% RELIABLE & NO EXTERNAL DEPENDENCY)
    // ------------------------------------------------------------------------
    const Icon = ({ name, className = "w-4 h-4" }) => {
      const icons = {
        LayoutDashboard: <svg className={className} fill="none" stroke="currentColor" strokeWidth="2" viewBox="0 0 24 24"><rect width="7" height="9" x="3" y="3" rx="1"/><rect width="7" height="5" x="14" y="3" rx="1"/><rect width="7" height="9" x="14" y="12" rx="1"/><rect width="7" height="5" x="3" y="16" rx="1"/></svg>,
        Users: <svg className={className} fill="none" stroke="currentColor" strokeWidth="2" viewBox="0 0 24 24"><path d="M16 21v-2a4 4 0 0 0-4-4H6a4 4 0 0 0-4 4v2"/><circle cx="9" cy="7" r="4"/><path d="M22 21v-2a4 4 0 0 0-3-3.87"/><path d="M16 3.13a4 4 0 0 1 0 7.75"/></svg>,
        Crown: <svg className={className} fill="none" stroke="currentColor" strokeWidth="2" viewBox="0 0 24 24"><path d="m2 4 3 12h14l3-12-6 7-4-7-4 7-6-7zm3 16h14v2H5z"/></svg>,
        CreditCard: <svg className={className} fill="none" stroke="currentColor" strokeWidth="2" viewBox="0 0 24 24"><rect width="20" height="14" x="2" y="5" rx="2"/><line x1="2" x2="22" y1="10" y2="10"/></svg>,
        Calendar: <svg className={className} fill="none" stroke="currentColor" strokeWidth="2" viewBox="0 0 24 24"><rect width="18" height="18" x="3" y="4" rx="2"/><path d="M16 2v4M8 2v4M3 10h18"/></svg>,
        MessageSquare: <svg className={className} fill="none" stroke="currentColor" strokeWidth="2" viewBox="0 0 24 24"><path d="M21 15a2 2 0 0 1-2 2H7l-4 4V5a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2z"/></svg>,
        BarChart3: <svg className={className} fill="none" stroke="currentColor" strokeWidth="2" viewBox="0 0 24 24"><path d="M3 3v18h18"/><path d="M18 17V9"/><path d="M13 17V5"/><path d="M8 17v-3"/></svg>,
        Settings: <svg className={className} fill="none" stroke="currentColor" strokeWidth="2" viewBox="0 0 24 24"><path d="M12.22 2h-.44a2 2 0 0 0-2 2v.18a2 2 0 0 1-1.13 1.57l-.31.13a2 2 0 0 1-2.73-.73l-.15-.28a2 2 0 0 0-2.83-2.83l-.28.15a2 2 0 0 1-.73 2.73l.13.31a2 2 0 0 1-1.57 1.13H4a2 2 0 0 0-2 2v.44a2 2 0 0 0 2 2h.18a2 2 0 0 1 1.57 1.13l.13.31a2 2 0 0 1-.73 2.73l-.15.28a2 2 0 0 0 2.83 2.83l.28-.15a2 2 0 0 1 2.73.73l.31.13a2 2 0 0 1 1.13 1.57V20a2 2 0 0 0 2 2h.44a2 2 0 0 0 2-2v-.18a2 2 0 0 1 1.13-1.57l.31-.13a2 2 0 0 1 2.73.73l.15.28a2 2 0 0 0 2.83-2.83l-.28-.15a2 2 0 0 1-.73-2.73l.13-.31a2 2 0 0 1 1.57-1.13H20a2 2 0 0 0 2-2v-.44a2 2 0 0 0-2-2h-.18a2 2 0 0 1-1.57-1.13l-.13-.31a2 2 0 0 1 .73-2.73l.15-.28a2 2 0 0 0-2.83-2.83l-.28.15a2 2 0 0 1-2.73-.73l-.31-.13a2 2 0 0 1-1.13-1.57V4a2 2 0 0 0-2-2z"/><circle cx="12" cy="12" r="3"/></svg>,
        ShieldCheck: <svg className={className} fill="none" stroke="currentColor" strokeWidth="2" viewBox="0 0 24 24"><path d="M12 22s8-4 8-10V5l-8-3-8 3v7c0 6 8 10 8 10z"/><path d="m9 12 2 2 4-4"/></svg>,
        Building2: <svg className={className} fill="none" stroke="currentColor" strokeWidth="2" viewBox="0 0 24 24"><path d="M6 22V4a2 2 0 0 1 2-2h8a2 2 0 0 1 2 2v18Z"/><path d="M6 12H4a2 2 0 0 0-2 2v6a2 2 0 0 0 2 2h2"/><path d="M18 9h2a2 2 0 0 1 2 2v9a2 2 0 0 1-2 2h-2"/><path d="M10 6h4"/><path d="M10 10h4"/><path d="M10 14h4"/><path d="M10 18h4"/></svg>,
        Plus: <svg className={className} fill="none" stroke="currentColor" strokeWidth="2" viewBox="0 0 24 24"><path d="M5 12h14M12 5v14"/></svg>,
        Search: <svg className={className} fill="none" stroke="currentColor" strokeWidth="2" viewBox="0 0 24 24"><circle cx="11" cy="11" r="8"/><path d="m21 21-4.3-4.3"/></svg>,
        CheckCircle2: <svg className={className} fill="none" stroke="currentColor" strokeWidth="2" viewBox="0 0 24 24"><circle cx="12" cy="12" r="10"/><path d="m9 12 2 2 4-4"/></svg>,
        AlertCircle: <svg className={className} fill="none" stroke="currentColor" strokeWidth="2" viewBox="0 0 24 24"><circle cx="12" cy="12" r="10"/><line x1="12" x2="12" y1="8" y2="12"/><line x1="12" x2="12.01" y1="16" y2="16"/></svg>,
        Clock: <svg className={className} fill="none" stroke="currentColor" strokeWidth="2" viewBox="0 0 24 24"><circle cx="12" cy="12" r="10"/><polyline points="12 6 12 12 16 14"/></svg>,
        ArrowUpRight: <svg className={className} fill="none" stroke="currentColor" strokeWidth="2" viewBox="0 0 24 24"><path d="M7 7h10v10"/><path d="M7 17 17 7"/></svg>,
        LogOut: <svg className={className} fill="none" stroke="currentColor" strokeWidth="2" viewBox="0 0 24 24"><path d="M9 21H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h4"/><polyline points="16 17 21 12 16 7"/><line x1="21" x2="9" y1="12" y2="12"/></svg>,
        Menu: <svg className={className} fill="none" stroke="currentColor" strokeWidth="2" viewBox="0 0 24 24"><line x1="4" x2="20" y1="12" y2="12"/><line x1="4" x2="20" y1="6" y2="6"/><line x1="4" x2="20" y1="18" y2="18"/></svg>,
        X: <svg className={className} fill="none" stroke="currentColor" strokeWidth="2" viewBox="0 0 24 24"><path d="M18 6 6 18"/><path d="m6 6 12 12"/></svg>,
        Send: <svg className={className} fill="none" stroke="currentColor" strokeWidth="2" viewBox="0 0 24 24"><path d="m22 2-7 20-4-9-9-4Z"/><path d="M22 2 11 13"/></svg>,
        Trash2: <svg className={className} fill="none" stroke="currentColor" strokeWidth="2" viewBox="0 0 24 24"><path d="M3 6h18"/><path d="M19 6v14c0 1-1 2-2 2H7c-1 0-2-1-2-2V6"/><path d="M8 6V4c0-1 1-2 2-2h4c1 0 2 1 2 2v2"/><line x1="10" x2="10" y1="11" y2="17"/><line x1="14" x2="14" y1="11" y2="17"/></svg>,
        Edit3: <svg className={className} fill="none" stroke="currentColor" strokeWidth="2" viewBox="0 0 24 24"><path d="M12 20h9"/><path d="M16.5 3.5a2.12 2.12 0 0 1 3 3L7 19l-4 1 1-4Z"/></svg>,
        Database: <svg className={className} fill="none" stroke="currentColor" strokeWidth="2" viewBox="0 0 24 24"><ellipse cx="12" cy="5" rx="9" ry="3"/><path d="M3 5v14c0 1.66 4 3 9 3s9-1.34 9-3V5"/><path d="M3 12c0 1.66 4 3 9 3s9-1.34 9-3"/></svg>,
        Lock: <svg className={className} fill="none" stroke="currentColor" strokeWidth="2" viewBox="0 0 24 24"><rect width="18" height="11" x="3" y="11" rx="2" ry="2"/><path d="M7 11V7a5 5 0 0 1 10 0v4"/></svg>,
        Sparkles: <svg className={className} fill="none" stroke="currentColor" strokeWidth="2" viewBox="0 0 24 24"><path d="m12 3-1.9 5.8a2 2 0 0 1-1.3 1.3L3 12l5.8 1.9a2 2 0 0 1 1.3 1.3L12 21l1.9-5.8a2 2 0 0 1 1.3-1.3L21 12l-5.8-1.9a2 2 0 0 1-1.3-1.3Z"/></svg>,
        ChevronRight: <svg className={className} fill="none" stroke="currentColor" strokeWidth="2" viewBox="0 0 24 24"><path d="m9 18 6-6-6-6"/></svg>,
        Copy: <svg className={className} fill="none" stroke="currentColor" strokeWidth="2" viewBox="0 0 24 24"><rect width="14" height="14" x="8" y="8" rx="2" ry="2"/><path d="M4 16c-1.1 0-2-.9-2-2V4c0-1.1.9-2 2-2h10c1.1 0 2 .9 2 2"/></svg>,
        UserPlus: <svg className={className} fill="none" stroke="currentColor" strokeWidth="2" viewBox="0 0 24 24"><path d="M16 21v-2a4 4 0 0 0-4-4H6a4 4 0 0 0-4 4v2"/><circle cx="9" cy="7" r="4"/><line x1="19" x2="19" y1="8" y2="14"/><line x1="22" x2="16" y1="11" y2="11"/></svg>,
        CalendarCheck: <svg className={className} fill="none" stroke="currentColor" strokeWidth="2" viewBox="0 0 24 24"><rect width="18" height="18" x="3" y="4" rx="2"/><path d="M16 2v4M8 2v4M3 10h18"/><path d="m9 16 2 2 4-4"/></svg>,
        KeyRound: <svg className={className} fill="none" stroke="currentColor" strokeWidth="2" viewBox="0 0 24 24"><path d="M2 18v3c0 .6.4 1 1 1h4v-3h3v-3h2l1.4-1.4a6.5 6.5 0 1 0-4-4Z"/><circle cx="16.5" cy="7.5" r=".5"/></svg>,
        Download: <svg className={className} fill="none" stroke="currentColor" strokeWidth="2" viewBox="0 0 24 24"><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/><polyline points="7 10 12 15 17 10"/><line x1="12" x2="12" y1="15" y2="3"/></svg>,
        Check: <svg className={className} fill="none" stroke="currentColor" strokeWidth="2" viewBox="0 0 24 24"><polyline points="20 6 9 17 4 12"/></svg>
      };
      return icons[name] || <span />;
    };

    // ------------------------------------------------------------------------
    // PRODUCTION SUPABASE SQL SCHEMA & RLS POLICIES
    // ------------------------------------------------------------------------
    const SUPABASE_SCHEMA_SQL = `-- ============================================================================
-- SMART DESK PRO — PRODUCTION POSTGRESQL + SUPABASE RLS SCHEMA
-- Run this in your Supabase SQL Editor to provision multi-tenant tables & RLS.
-- ============================================================================

create extension if not exists "uuid-ossp";

-- 1. Businesses (Tenants)
create table if not exists public.businesses (
  id uuid primary key default uuid_generate_v4(),
  owner_id uuid not null references auth.users(id) on delete cascade,
  name text not null,
  slug text unique not null,
  industry text not null,
  phone text,
  email text,
  currency text not null default 'INR',
  timezone text not null default 'Asia/Kolkata',
  whatsapp_mode text not null default 'click_to_chat' check (whatsapp_mode in ('click_to_chat', 'cloud_api')),
  whatsapp_phone_number_id text,
  whatsapp_business_account_id text,
  subscription_tier text not null default 'starter' check (subscription_tier in ('starter', 'growth', 'enterprise')),
  subscription_status text not null default 'trialing' check (subscription_status in ('trialing', 'active', 'past_due', 'canceled', 'pending_gateway')),
  trial_ends_at timestamptz not null default (now() + interval '14 days'),
  created_at timestamptz not null default now()
);

-- 2. Profiles & Workspace Membership
create table if not exists public.profiles (
  id uuid primary key references auth.users(id) on delete cascade,
  email text not null,
  full_name text not null,
  role text not null default 'owner' check (role in ('owner', 'staff', 'super_admin')),
  business_id uuid references public.businesses(id) on delete set null,
  created_at timestamptz not null default now()
);

-- 3. Customers (Strictly isolated by business_id)
create table if not exists public.customers (
  id uuid primary key default uuid_generate_v4(),
  business_id uuid not null references public.businesses(id) on delete cascade,
  full_name text not null,
  email text,
  phone text not null,
  whatsapp_opt_in boolean not null default true,
  tags text[] default '{}',
  notes text,
  status text not null default 'active' check (status in ('active', 'inactive', 'lead')),
  total_spent numeric(12,2) not null default 0,
  last_visit_at timestamptz,
  created_at timestamptz not null default now()
);

-- 4. Membership Plans
create table if not exists public.membership_plans (
  id uuid primary key default uuid_generate_v4(),
  business_id uuid not null references public.businesses(id) on delete cascade,
  name text not null,
  description text,
  price numeric(12,2) not null check (price >= 0),
  duration_days integer not null check (duration_days > 0),
  is_active boolean not null default true,
  created_at timestamptz not null default now()
);

-- 5. Customer Memberships
create table if not exists public.customer_memberships (
  id uuid primary key default uuid_generate_v4(),
  business_id uuid not null references public.businesses(id) on delete cascade,
  customer_id uuid not null references public.customers(id) on delete cascade,
  plan_id uuid not null references public.membership_plans(id) on delete restrict,
  start_date date not null,
  end_date date not null,
  status text not null default 'active' check (status in ('active', 'expiring_soon', 'expired', 'paused')),
  auto_renew boolean not null default false,
  created_at timestamptz not null default now()
);

-- 6. Payments Ledger
create table if not exists public.payments (
  id uuid primary key default uuid_generate_v4(),
  business_id uuid not null references public.businesses(id) on delete cascade,
  customer_id uuid not null references public.customers(id) on delete cascade,
  membership_id uuid references public.customer_memberships(id) on delete set null,
  amount numeric(12,2) not null check (amount >= 0),
  method text not null check (method in ('upi', 'card', 'cash', 'bank_transfer', 'razorpay')),
  status text not null default 'paid' check (status in ('paid', 'pending', 'failed', 'refunded')),
  reference_id text,
  notes text,
  paid_at timestamptz not null default now(),
  created_at timestamptz not null default now()
);

-- 7. Appointments
create table if not exists public.appointments (
  id uuid primary key default uuid_generate_v4(),
  business_id uuid not null references public.businesses(id) on delete cascade,
  customer_id uuid not null references public.customers(id) on delete cascade,
  title text not null,
  scheduled_at timestamptz not null,
  duration_minutes integer not null default 30,
  status text not null default 'scheduled' check (status in ('scheduled', 'completed', 'cancelled', 'no_show')),
  assigned_staff text,
  notes text,
  created_at timestamptz not null default now()
);

-- 8. Follow-Up Tasks
create table if not exists public.follow_ups (
  id uuid primary key default uuid_generate_v4(),
  business_id uuid not null references public.businesses(id) on delete cascade,
  customer_id uuid not null references public.customers(id) on delete cascade,
  reason text not null,
  due_date date not null,
  priority text not null default 'medium' check (priority in ('low', 'medium', 'high')),
  completed boolean not null default false,
  created_at timestamptz not null default now()
);

-- 9. WhatsApp Templates & Reminder History
create table if not exists public.whatsapp_templates (
  id uuid primary key default uuid_generate_v4(),
  business_id uuid not null references public.businesses(id) on delete cascade,
  name text not null,
  category text not null,
  body text not null,
  created_at timestamptz not null default now()
);

create table if not exists public.reminder_logs (
  id uuid primary key default uuid_generate_v4(),
  business_id uuid not null references public.businesses(id) on delete cascade,
  customer_id uuid not null references public.customers(id) on delete cascade,
  template_id uuid references public.whatsapp_templates(id) on delete set null,
  channel text not null default 'whatsapp_click',
  rendered_message text not null,
  scheduled_for timestamptz not null default now(),
  sent_at timestamptz,
  status text not null default 'scheduled',
  created_at timestamptz not null default now()
);

-- 10. SaaS Subscription Billing Orders (Razorpay Ready)
create table if not exists public.saas_subscription_orders (
  id uuid primary key default uuid_generate_v4(),
  business_id uuid not null references public.businesses(id) on delete cascade,
  target_tier text not null,
  billing_cycle text not null check (billing_cycle in ('monthly', 'yearly')),
  amount_inr numeric(12,2) not null,
  gateway text not null default 'razorpay',
  gateway_order_id text,
  gateway_payment_id text,
  status text not null default 'created' check (status in ('created', 'authorized', 'captured', 'failed')),
  created_at timestamptz not null default now()
);

-- ============================================================================
-- ROW LEVEL SECURITY (RLS) HELPER & MULTI-TENANT ISOLATION POLICIES
-- ============================================================================

create or replace function public.current_user_business_id()
returns uuid
language sql
stable
security definer
as $$
  select business_id from public.profiles where id = auth.uid()
$$;

alter table public.businesses enable row level security;
alter table public.profiles enable row level security;
alter table public.customers enable row level security;
alter table public.membership_plans enable row level security;
alter table public.customer_memberships enable row level security;
alter table public.payments enable row level security;
alter table public.appointments enable row level security;
alter table public.follow_ups enable row level security;
alter table public.whatsapp_templates enable row level security;
alter table public.reminder_logs enable row level security;
alter table public.saas_subscription_orders enable row level security;

create policy "tenant_isolation_customers" on public.customers
  for all using (business_id = public.current_user_business_id())
  with check (business_id = public.current_user_business_id());

create policy "tenant_isolation_plans" on public.membership_plans
  for all using (business_id = public.current_user_business_id())
  with check (business_id = public.current_user_business_id());

create policy "tenant_isolation_memberships" on public.customer_memberships
  for all using (business_id = public.current_user_business_id())
  with check (business_id = public.current_user_business_id());

create policy "tenant_isolation_payments" on public.payments
  for all using (business_id = public.current_user_business_id())
  with check (business_id = public.current_user_business_id());

create policy "tenant_isolation_appointments" on public.appointments
  for all using (business_id = public.current_user_business_id())
  with check (business_id = public.current_user_business_id());

create policy "tenant_isolation_follow_ups" on public.follow_ups
  for all using (business_id = public.current_user_business_id())
  with check (business_id = public.current_user_business_id());

create policy "tenant_isolation_wa_templates" on public.whatsapp_templates
  for all using (business_id = public.current_user_business_id())
  with check (business_id = public.current_user_business_id());

create policy "tenant_isolation_reminder_logs" on public.reminder_logs
  for all using (business_id = public.current_user_business_id())
  with check (business_id = public.current_user_business_id());`;

    const SAAS_PLANS = [
      {
        id: 'starter',
        name: 'Starter Workspace',
        monthly_price_inr: 999,
        yearly_price_inr: 9990,
        max_customers: 250,
        max_staff: 2,
        features: [
          'Isolated Multi-Tenant Workspace',
          'Up to 250 Active Customers',
          'Click-to-WhatsApp Reminder Templates',
          'Membership & Payment Ledger',
          'Basic Revenue & Retention Reports'
        ]
      },
      {
        id: 'growth',
        name: 'Growth Pro',
        monthly_price_inr: 2499,
        yearly_price_inr: 24990,
        max_customers: 2500,
        max_staff: 10,
        features: [
          'Everything in Starter',
          'Up to 2,500 Active Customers',
          'Official WhatsApp Cloud API Ready',
          'Automated Renewal & Follow-Up Queues',
          'CSV Data Export & Cohort Analytics'
        ]
      },
      {
        id: 'enterprise',
        name: 'Enterprise Scale',
        monthly_price_inr: 5999,
        yearly_price_inr: 59990,
        max_customers: 'Unlimited',
        max_staff: 'Unlimited',
        features: [
          'Unlimited Customers & Staff Seats',
          'Dedicated Supabase RLS Isolation Audit',
          'Custom Webhook & API Integrations',
          'Priority Onboarding & SLA Support',
          'Multi-Branch Consolidated Reporting'
        ]
      }
    ];

    class SupabaseServiceAdapter {
      constructor(url = '', anonKey = '') {
        this.url = (url || '').replace(/\/$/, '');
        this.anonKey = anonKey || '';
        this.accessToken = null;
      }
      configure(url, anonKey) {
        this.url = (url || '').replace(/\/$/, '');
        this.anonKey = anonKey || '';
      }
      isConfigured() {
        return Boolean(this.url && this.anonKey && this.url.startsWith('https://'));
      }
      headers() {
        return {
          apikey: this.anonKey,
          Authorization: `Bearer ${this.accessToken || this.anonKey}`,
          'Content-Type': 'application/json',
          Prefer: 'return=representation'
        };
      }
      async signUp(email, password, fullName) {
        if (!this.isConfigured()) {
          return {
            user: { id: `usr_${Math.random().toString(36).slice(2, 10)}`, email, user_metadata: { full_name: fullName } },
            mode: 'local_workspace'
          };
        }
        const res = await fetch(`${this.url}/auth/v1/signup`, {
          method: 'POST',
          headers: this.headers(),
          body: JSON.stringify({ email, password, data: { full_name: fullName } })
        });
        const data = await res.json();
        if (!res.ok) throw new Error(data.msg || data.error_description || 'Supabase signup failed');
        if (data.access_token) this.accessToken = data.access_token;
        return { user: data.user, mode: 'supabase_live' };
      }
      async signIn(email, password) {
        if (!this.isConfigured()) {
          return {
            user: { id: `usr_${Math.random().toString(36).slice(2, 10)}`, email, user_metadata: { full_name: email.split('@')[0] } },
            mode: 'local_workspace'
          };
        }
        const res = await fetch(`${this.url}/auth/v1/token?grant_type=password`, {
          method: 'POST',
          headers: this.headers(),
          body: JSON.stringify({ email, password })
        });
        const data = await res.json();
        if (!res.ok) throw new Error(data.error_description || data.msg || 'Invalid login credentials');
        this.accessToken = data.access_token;
        return { user: data.user, mode: 'supabase_live' };
      }
      async select(table, businessId) {
        if (!this.isConfigured()) return [];
        const query = businessId ? `?business_id=eq.${businessId}&order=created_at.desc` : '?order=created_at.desc';
        const res = await fetch(`${this.url}/rest/v1/${table}${query}`, { headers: this.headers() });
        if (!res.ok) throw new Error(`Failed querying ${table}`);
        return res.json();
      }
      async insert(table, payload) {
        if (!this.isConfigured()) return payload;
        const res = await fetch(`${this.url}/rest/v1/${table}`, {
          method: 'POST',
          headers: this.headers(),
          body: JSON.stringify(payload)
        });
        const data = await res.json();
        if (!res.ok) throw new Error(data.message || `Insert into ${table} failed`);
        return Array.isArray(data) ? data[0] : data;
      }
      async update(table, id, businessId, payload) {
        if (!this.isConfigured()) return payload;
        const res = await fetch(`${this.url}/rest/v1/${table}?id=eq.${id}&business_id=eq.${businessId}`, {
          method: 'PATCH',
          headers: this.headers(),
          body: JSON.stringify(payload)
        });
        const data = await res.json();
        if (!res.ok) throw new Error(data.message || `Update on ${table} failed`);
        return Array.isArray(data) ? data[0] : data;
      }
      async remove(table, id, businessId) {
        if (!this.isConfigured()) return;
        await fetch(`${this.url}/rest/v1/${table}?id=eq.${id}&business_id=eq.${businessId}`, {
          method: 'DELETE',
          headers: this.headers()
        });
      }
    }

    const supabaseClient = new SupabaseServiceAdapter();

    function formatCurrency(amount, currency = 'INR') {
      try {
        return new Intl.NumberFormat('en-IN', { style: 'currency', currency, maximumFractionDigits: 0 }).format(amount);
      } catch {
        return `${currency} ${Number(amount).toLocaleString()}`;
      }
    }

    function sanitizePhoneForWhatsApp(phone) {
      const digits = String(phone).replace(/\D/g, '');
      if (digits.length === 10) return `91${digits}`;
      return digits;
    }

    function renderWhatsAppMessage(templateBody, vars) {
      return templateBody
        .replace(/\{\{customer_name\}\}/g, vars.customer_name)
        .replace(/\{\{business_name\}\}/g, vars.business_name)
        .replace(/\{\{date\}\}/g, vars.date || new Date().toLocaleDateString())
        .replace(/\{\{plan_name\}\}/g, vars.plan_name || 'Membership')
        .replace(/\{\{amount\}\}/g, vars.amount || '');
    }

    function buildClickToWhatsAppUrl(phone, message) {
      const cleanPhone = sanitizePhoneForWhatsApp(phone);
      return `https://wa.me/${cleanPhone}?text=${encodeURIComponent(message)}`;
    }

    function copyTextSafe(text) {
      if (navigator.clipboard && window.isSecureContext) {
        navigator.clipboard.writeText(text).catch(() => {});
      } else {
        const ta = document.createElement('textarea');
        ta.value = text;
        ta.style.position = 'fixed';
        ta.style.left = '-9999px';
        document.body.appendChild(ta);
        ta.select();
        document.execCommand('copy');
        document.body.removeChild(ta);
      }
    }

    const Badge = ({ children, variant = 'neutral' }) => {
      const styles = {
        neutral: 'bg-slate-100 text-slate-700 border-slate-200',
        success: 'bg-emerald-50 text-emerald-700 border-emerald-200',
        warning: 'bg-amber-50 text-amber-700 border-amber-200',
        danger: 'bg-rose-50 text-rose-700 border-rose-200',
        indigo: 'bg-indigo-50 text-indigo-700 border-indigo-200'
      };
      return (
        <span className={`inline-flex items-center gap-1 px-2.5 py-0.5 rounded-full text-xs font-medium border ${styles[variant]}`}>
          {children}
        </span>
      );
    };

    const EmptyState = ({ iconName, title, description, actionLabel, onAction }) => (
      <div className="flex flex-col items-center justify-center text-center py-12 px-6 bg-white border border-dashed border-slate-300 rounded-2xl">
        <div className="w-12 h-12 rounded-2xl bg-indigo-50 text-indigo-600 flex items-center justify-center mb-4">
          <Icon name={iconName}
