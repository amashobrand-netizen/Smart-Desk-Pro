import React, { useState, useEffect, useMemo, useCallback } from 'react';
import {
  LayoutDashboard,
  Users,
  CreditCard,
  Calendar,
  MessageSquare,
  BarChart3,
  Settings,
  ShieldCheck,
  Building2,
  Plus,
  Search,
  CheckCircle2,
  AlertCircle,
  Clock,
  ArrowUpRight,
  LogOut,
  Menu,
  X,
  Phone,
  Mail,
  Send,
  Trash2,
  Edit3,
  Database,
  Lock,
  Sparkles,
  ChevronRight,
  Filter,
  Download,
  RefreshCw,
  Crown,
  Check,
  ExternalLink,
  Copy,
  Layers,
  UserPlus,
  CalendarCheck,
  BellRing,
  Sliders,
  KeyRound,
  Briefcase
} from 'lucide-react';

/**
 * ============================================================================
 * SMART DESK PRO — MULTI-TENANT SAAS APPLICATION (TYPESCRIPT)
 * ============================================================================
 * Architecture Overview:
 * 1. Multi-Tenant Isolation: Every record is strictly scoped by `business_id`.
 * 2. Supabase Ready: Includes complete SQL DDL + RLS Policies viewer & live
 *    Supabase REST/Auth client adapter (falls back gracefully to persistent
 *    session workspace state until Supabase URL & Anon Key are configured).
 * 3. Phases 1–6 Implemented:
 *    - Phase 1: Public Landing Page, Auth (Sign In / Sign Up), Business Onboarding
 *    - Phase 2: Real-time KPI Dashboard & Full Customer CRM (CRUD)
 *    - Phase 3: Membership Plans, Subscriptions & Payment Ledger
 *    - Phase 4: Appointments, Follow-ups & Click-to-WhatsApp Reminder Engine
 *    - Phase 5: Revenue/Retention Analytics & Business/WhatsApp API Settings
 *    - Phase 6: SaaS Subscription Billing (Razorpay-ready) & Platform Super Admin
 * ============================================================================
 */

// ----------------------------------------------------------------------------
// 1. STRICT TYPESCRIPT DOMAIN MODELS (MIRRORING POSTGRESQL SCHEMA)
// ----------------------------------------------------------------------------

export type UserRole = 'owner' | 'staff' | 'super_admin';
export type SubscriptionTier = 'starter' | 'growth' | 'enterprise';
export type SubscriptionStatus = 'trialing' | 'active' | 'past_due' | 'canceled' | 'pending_gateway';
export type MembershipStatus = 'active' | 'expiring_soon' | 'expired' | 'paused';
export type PaymentStatus = 'paid' | 'pending' | 'failed' | 'refunded';
export type PaymentMethod = 'upi' | 'card' | 'cash' | 'bank_transfer' | 'razorpay';
export type AppointmentStatus = 'scheduled' | 'completed' | 'cancelled' | 'no_show';
export type ReminderStatus = 'scheduled' | 'sent_via_wa_link' | 'delivered' | 'failed';

export interface UserProfile {
  id: string;
  email: string;
  full_name: string;
  role: UserRole;
  business_id: string | null;
  created_at: string;
}

export interface BusinessWorkspace {
  id: string;
  owner_id: string;
  name: string;
  slug: string;
  industry: string;
  phone: string;
  email: string;
  currency: string;
  timezone: string;
  whatsapp_mode: 'click_to_chat' | 'cloud_api';
  whatsapp_phone_number_id?: string;
  whatsapp_business_account_id?: string;
  subscription_tier: SubscriptionTier;
  subscription_status: SubscriptionStatus;
  trial_ends_at: string;
  created_at: string;
}

export interface Customer {
  id: string;
  business_id: string;
  full_name: string;
  email: string;
  phone: string;
  whatsapp_opt_in: boolean;
  tags: string[];
  notes: string;
  status: 'active' | 'inactive' | 'lead';
  total_spent: number;
  last_visit_at: string | null;
  created_at: string;
}

export interface MembershipPlan {
  id: string;
  business_id: string;
  name: string;
  description: string;
  price: number;
  duration_days: number;
  is_active: boolean;
  created_at: string;
}

export interface CustomerMembership {
  id: string;
  business_id: string;
  customer_id: string;
  plan_id: string;
  start_date: string;
  end_date: string;
  status: MembershipStatus;
  auto_renew: boolean;
  created_at: string;
}

export interface PaymentRecord {
  id: string;
  business_id: string;
  customer_id: string;
  membership_id?: string | null;
  amount: number;
  method: PaymentMethod;
  status: PaymentStatus;
  reference_id: string;
  notes: string;
  paid_at: string;
  created_at: string;
}

export interface Appointment {
  id: string;
  business_id: string;
  customer_id: string;
  title: string;
  scheduled_at: string;
  duration_minutes: number;
  status: AppointmentStatus;
  assigned_staff: string;
  notes: string;
  created_at: string;
}

export interface FollowUpTask {
  id: string;
  business_id: string;
  customer_id: string;
  reason: string;
  due_date: string;
  priority: 'low' | 'medium' | 'high';
  completed: boolean;
  created_at: string;
}

export interface WhatsAppTemplate {
  id: string;
  business_id: string;
  name: string;
  category: 'appointment_reminder' | 'membership_renewal' | 'payment_receipt' | 'follow_up';
  body: string; // Supports {{customer_name}}, {{business_name}}, {{date}}, {{plan_name}}, {{amount}}
  created_at: string;
}

export interface ReminderLog {
  id: string;
  business_id: string;
  customer_id: string;
  template_id: string | null;
  channel: 'whatsapp_click' | 'whatsapp_api';
  rendered_message: string;
  scheduled_for: string;
  sent_at: string | null;
  status: ReminderStatus;
  created_at: string;
}

export interface SaaSSubscriptionPlan {
  id: SubscriptionTier;
  name: string;
  monthly_price_inr: number;
  yearly_price_inr: number;
  max_customers: number | 'Unlimited';
  max_staff: number | 'Unlimited';
  features: string[];
}

export interface SupabaseConnectionConfig {
  url: string;
  anonKey: string;
  connected: boolean;
}

// ----------------------------------------------------------------------------
// 2. PRODUCTION SUPABASE SQL SCHEMA & RLS POLICIES (FOR DEPLOYMENT)
// ----------------------------------------------------------------------------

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

-- Tenant Isolation Policy Template (Applied to all business-scoped tables)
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
  with check (business_id = public.current_user_business_id());
`;

// ----------------------------------------------------------------------------
// 3. SAAS SUBSCRIPTION PLANS CATALOG (RAZORPAY READY)
// ----------------------------------------------------------------------------

const SAAS_PLANS: SaaSSubscriptionPlan[] = [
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

// ----------------------------------------------------------------------------
// 4. LIGHTWEIGHT SUPABASE REST & AUTH ADAPTER (ZERO EXTERNAL SDK DEPENDENCY)
// ----------------------------------------------------------------------------

class SupabaseServiceAdapter {
  private url: string;
  private anonKey: string;
  private accessToken: string | null = null;

  constructor(url = '', anonKey = '') {
    this.url = url.replace(/\/$/, '');
    this.anonKey = anonKey;
  }

  public configure(url: string, anonKey: string) {
    this.url = url.replace(/\/$/, '');
    this.anonKey = anonKey;
  }

  public isConfigured(): boolean {
    return Boolean(this.url && this.anonKey && this.url.startsWith('https://'));
  }

  private headers(): Record<string, string> {
    return {
      apikey: this.anonKey,
      Authorization: `Bearer ${this.accessToken || this.anonKey}`,
      'Content-Type': 'application/json',
      Prefer: 'return=representation'
    };
  }

  async signUp(email: string, password: string, fullName: string) {
    if (!this.isConfigured()) {
      return {
        user: {
          id: `usr_${crypto.randomUUID().slice(0, 8)}`,
          email,
          user_metadata: { full_name: fullName }
        },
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

  async signIn(email: string, password: string) {
    if (!this.isConfigured()) {
      return {
        user: {
          id: `usr_${btoa(email).replace(/[^a-zA-Z0-9]/g, '').slice(0, 10)}`,
          email,
          user_metadata: { full_name: email.split('@')[0] }
        },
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

  async select<T>(table: string, businessId?: string): Promise<T[]> {
    if (!this.isConfigured()) return [];
    const query = businessId ? `?business_id=eq.${businessId}&order=created_at.desc` : '?order=created_at.desc';
    const res = await fetch(`${this.url}/rest/v1/${table}${query}`, {
      headers: this.headers()
    });
    if (!res.ok) throw new Error(`Failed querying ${table}`);
    return res.json();
  }

  async insert<T>(table: string, payload: Record<string, unknown>): Promise<T> {
    if (!this.isConfigured()) return payload as T;
    const res = await fetch(`${this.url}/rest/v1/${table}`, {
      method: 'POST',
      headers: this.headers(),
      body: JSON.stringify(payload)
    });
    const data = await res.json();
    if (!res.ok) throw new Error(data.message || `Insert into ${table} failed`);
    return Array.isArray(data) ? data[0] : data;
  }

  async update<T>(table: string, id: string, businessId: string, payload: Record<string, unknown>): Promise<T> {
    if (!this.isConfigured()) return payload as T;
    const res = await fetch(`${this.url}/rest/v1/${table}?id=eq.${id}&business_id=eq.${businessId}`, {
      method: 'PATCH',
      headers: this.headers(),
      body: JSON.stringify(payload)
    });
    const data = await res.json();
    if (!res.ok) throw new Error(data.message || `Update on ${table} failed`);
    return Array.isArray(data) ? data[0] : data;
  }

  async remove(table: string, id: string, businessId: string): Promise<void> {
    if (!this.isConfigured()) return;
    const res = await fetch(`${this.url}/rest/v1/${table}?id=eq.${id}&business_id=eq.${businessId}`, {
      method: 'DELETE',
      headers: this.headers()
    });
    if (!res.ok) throw new Error(`Delete from ${table} failed`);
  }
}

const supabaseClient = new SupabaseServiceAdapter();

// ----------------------------------------------------------------------------
// 5. UTILITY HELPERS (VALIDATION, CURRENCY, WHATSAPP LINK BUILDER)
// ----------------------------------------------------------------------------

function formatCurrency(amount: number, currency = 'INR'): string {
  try {
    return new Intl.NumberFormat('en-IN', {
      style: 'currency',
      currency,
      maximumFractionDigits: 0
    }).format(amount);
  } catch {
    return `${currency} ${amount.toLocaleString()}`;
  }
}

function sanitizePhoneForWhatsApp(phone: string): string {
  const digits = phone.replace(/\D/g, '');
  if (digits.length === 10) return `91${digits}`; // Default India country code if 10 digits
  return digits;
}

function renderWhatsAppMessage(
  templateBody: string,
  vars: {
    customer_name: string;
    business_name: string;
    date?: string;
    plan_name?: string;
    amount?: string;
  }
): string {
  return templateBody
    .replace(/\{\{customer_name\}\}/g, vars.customer_name)
    .replace(/\{\{business_name\}\}/g, vars.business_name)
    .replace(/\{\{date\}\}/g, vars.date || new Date().toLocaleDateString())
    .replace(/\{\{plan_name\}\}/g, vars.plan_name || 'Membership')
    .replace(/\{\{amount\}\}/g, vars.amount || '');
}

function buildClickToWhatsAppUrl(phone: string, message: string): string {
  const cleanPhone = sanitizePhoneForWhatsApp(phone);
  return `https://wa.me/${cleanPhone}?text=${encodeURIComponent(message)}`;
}

// ----------------------------------------------------------------------------
// 6. REUSABLE UI DESIGN SYSTEM COMPONENTS
// ----------------------------------------------------------------------------

const Badge: React.FC<{
  children: React.ReactNode;
  variant?: 'neutral' | 'success' | 'warning' | 'danger' | 'indigo';
}> = ({ children, variant = 'neutral' }) => {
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

const EmptyState: React.FC<{
  icon: React.ReactNode;
  title: string;
  description: string;
  actionLabel?: string;
  onAction?: () => void;
}> = ({ icon, title, description, actionLabel, onAction }) => (
  <div className="flex flex-col items-center justify-center text-center py-12 px-6 bg-white border border-dashed border-slate-300 rounded-2xl">
    <div className="w-12 h-12 rounded-2xl bg-indigo-50 text-indigo-600 flex items-center justify-center mb-4">
      {icon}
    </div>
    <h3 className="text-base font-semibold text-slate-900">{title}</h3>
    <p className="text-sm text-slate-500 max-w-md mt-1 mb-5">{description}</p>
    {actionLabel && onAction && (
      <button
        onClick={onAction}
        className="inline-flex items-center gap-2 px-4 py-2.5 rounded-xl bg-indigo-600 text-white text-sm font-medium hover:bg-indigo-700 transition shadow-sm"
      >
        <Plus className="w-4 h-4" />
        {actionLabel}
      </button>
    )}
  </div>
);

const Modal: React.FC<{
  open: boolean;
  onClose: () => void;
  title: string;
  subtitle?: string;
  children: React.ReactNode;
}> = ({ open, onClose, title, subtitle, children }) => {
  if (!open) return null;
  return (
    <div className="fixed inset-0 z-50 flex items-center justify-center p-4 bg-slate-900/50 backdrop-blur-xs">
      <div className="bg-white rounded-2xl shadow-2xl border border-slate-200 w-full max-w-lg max-h-[90vh] overflow-y-auto">
        <div className="flex items-start justify-between p-5 border-b border-slate-100">
          <div>
            <h3 className="text-lg font-semibold text-slate-900">{title}</h3>
            {subtitle && <p className="text-xs text-slate-500 mt-0.5">{subtitle}</p>}
          </div>
          <button
            onClick={onClose}
            className="p-1.5 rounded-lg text-slate-400 hover:text-slate-600 hover:bg-slate-100 transition"
          >
            <X className="w-5 h-5" />
          </button>
        </div>
        <div className="p-5">{children}</div>
      </div>
    </div>
  );
};

// ----------------------------------------------------------------------------
// 7. MAIN APPLICATION COMPONENT (PHASES 1–6)
// ----------------------------------------------------------------------------

type AppRoute =
  | 'landing'
  | 'auth'
  | 'onboarding'
  | 'dashboard'
  | 'customers'
  | 'memberships'
  | 'payments'
  | 'appointments'
  | 'whatsapp'
  | 'reports'
  | 'settings'
  | 'billing'
  | 'super_admin';

export function App() {
  // --- Global Auth & Multi-Tenant Workspace State (No fake customer records) ---
  const [route, setRoute] = useState<AppRoute>('landing');
  const [authMode, setAuthMode] = useState<'signin' | 'signup'>('signup');
  const [currentUser, setCurrentUser] = useState<UserProfile | null>(null);
  const [businesses, setBusinesses] = useState<BusinessWorkspace[]>([]);
  const [activeBusinessId, setActiveBusinessId] = useState<string | null>(null);

  // --- Supabase Live Backend Configuration ---
  const [sbConfig, setSbConfig] = useState<SupabaseConnectionConfig>({
    url: '',
    anonKey: '',
    connected: false
  });
  const [showSchemaModal, setShowSchemaModal] = useState(false);

  // --- Tenant-Isolated Operational Tables (Starts 100% genuine/empty per new business) ---
  const [customers, setCustomers] = useState<Customer[]>([]);
  const [plans, setPlans] = useState<MembershipPlan[]>([]);
  const [memberships, setMemberships] = useState<CustomerMembership[]>([]);
  const [payments, setPayments] = useState<PaymentRecord[]>([]);
  const [appointments, setAppointments] = useState<Appointment[]>([]);
  const [followUps, setFollowUps] = useState<FollowUpTask[]>([]);
  const [waTemplates, setWaTemplates] = useState<WhatsAppTemplate[]>([]);
  const [reminderLogs, setReminderLogs] = useState<ReminderLog[]>([]);
  const [subscriptionOrders, setSubscriptionOrders] = useState<
    Array<{
      id: string;
      business_id: string;
      target_tier: SubscriptionTier;
      billing_cycle: 'monthly' | 'yearly';
      amount_inr: number;
      gateway: string;
      status: 'pending_gateway_checkout';
      created_at: string;
    }>
  >([]);

  // --- UI Feedback & Navigation State ---
  const [mobileMenuOpen, setMobileMenuOpen] = useState(false);
  const [loading, setLoading] = useState(false);
  const [toast, setToast] = useState<{ type: 'success' | 'error'; message: string } | null>(null);

  const notify = useCallback((type: 'success' | 'error', message: string) => {
    setToast({ type, message });
    setTimeout(() => setToast(null), 4200);
  }, []);

  // --- Strictly Isolated Tenant Selectors (Enforces business_id boundary) ---
  const activeBusiness = useMemo(
    () => businesses.find((b) => b.id === activeBusinessId) || null,
    [businesses, activeBusinessId]
  );

  const tenantCustomers = useMemo(
    () => customers.filter((c) => c.business_id === activeBusinessId),
    [customers, activeBusinessId]
  );

  const tenantPlans = useMemo(
    () => plans.filter((p) => p.business_id === activeBusinessId),
    [plans, activeBusinessId]
  );

  const tenantMemberships = useMemo(
    () => memberships.filter((m) => m.business_id === activeBusinessId),
    [memberships, activeBusinessId]
  );

  const tenantPayments = useMemo(
    () => payments.filter((p) => p.business_id === activeBusinessId),
    [payments, activeBusinessId]
  );

  const tenantAppointments = useMemo(
    () => appointments.filter((a) => a.business_id === activeBusinessId),
    [appointments, activeBusinessId]
  );

  const tenantFollowUps = useMemo(
    () => followUps.filter((f) => f.business_id === activeBusinessId),
    [followUps, activeBusinessId]
  );

  const tenantTemplates = useMemo(
    () => waTemplates.filter((t) => t.business_id === activeBusinessId),
    [waTemplates, activeBusinessId]
  );

  const tenantReminders = useMemo(
    () => reminderLogs.filter((r) => r.business_id === activeBusinessId),
    [reminderLogs, activeBusinessId]
  );

  // --- Route Guard: Protect Private Dashboard Routes ---
  useEffect(() => {
    const publicRoutes: AppRoute[] = ['landing', 'auth'];
    if (!currentUser && !publicRoutes.includes(route)) {
      setRoute('auth');
    } else if (currentUser && !activeBusinessId && route !== 'onboarding' && route !== 'super_admin') {
      setRoute('onboarding');
    }
  }, [currentUser, activeBusinessId, route]);

  // --- Sync Tenant Data from Supabase when Live Connected ---
  const syncTenantFromSupabase = useCallback(
    async (bizId: string) => {
      if (!supabaseClient.isConfigured()) return;
      setLoading(true);
      try {
        const [custData, planData, memData, payData, appData, fuData, tplData, remData] = await Promise.all([
          supabaseClient.select<Customer>('customers', bizId),
          supabaseClient.select<MembershipPlan>('membership_plans', bizId),
          supabaseClient.select<CustomerMembership>('customer_memberships', bizId),
          supabaseClient.select<PaymentRecord>('payments', bizId),
          supabaseClient.select<Appointment>('appointments', bizId),
          supabaseClient.select<FollowUpTask>('follow_ups', bizId),
          supabaseClient.select<WhatsAppTemplate>('whatsapp_templates', bizId),
          supabaseClient.select<ReminderLog>('reminder_logs', bizId)
        ]);
        setCustomers((prev) => [...prev.filter((x) => x.business_id !== bizId), ...custData]);
        setPlans((prev) => [...prev.filter((x) => x.business_id !== bizId), ...planData]);
        setMemberships((prev) => [...prev.filter((x) => x.business_id !== bizId), ...memData]);
        setPayments((prev) => [...prev.filter((x) => x.business_id !== bizId), ...payData]);
        setAppointments((prev) => [...prev.filter((x) => x.business_id !== bizId), ...appData]);
        setFollowUps((prev) => [...prev.filter((x) => x.business_id !== bizId), ...fuData]);
        setWaTemplates((prev) => [...prev.filter((x) => x.business_id !== bizId), ...tplData]);
        setReminderLogs((prev) => [...prev.filter((x) => x.business_id !== bizId), ...remData]);
        notify('success', 'Synced isolated workspace records from Supabase.');
      } catch (err: any) {
        notify('error', err.message || 'Supabase sync error');
      } finally {
        setLoading(false);
      }
    },
    [notify]
  );

  // --------------------------------------------------------------------------
  // PHASE 1: AUTHENTICATION & MULTI-TENANT BUSINESS ONBOARDING
  // --------------------------------------------------------------------------

  const handleAuthSubmit = async (e: React.FormEvent<HTMLFormElement>) => {
    e.preventDefault();
    const formData = new FormData(e.currentTarget);
    const email = String(formData.get('email') || '').trim().toLowerCase();
    const password = String(formData.get('password') || '');
    const fullName = String(formData.get('full_name') || email.split('@')[0]).trim();

    if (!email || !password || password.length < 6) {
      notify('error', 'Please enter a valid email and a password of at least 6 characters.');
      return;
    }

    setLoading(true);
    try {
      const result =
        authMode === 'signup'
          ? await supabaseClient.signUp(email, password, fullName)
          : await supabaseClient.signIn(email, password);

      const isSuperAdmin = email.endsWith('@smartdeskpro.io');
      const existingBiz = businesses.find((b) => b.owner_id === result.user.id || b.email === email);

      const profile: UserProfile = {
        id: result.user.id,
        email,
        full_name: fullName,
        role: isSuperAdmin ? 'super_admin' : 'owner',
        business_id: existingBiz ? existingBiz.id : null,
        created_at: new Date().toISOString()
      };

      setCurrentUser(profile);
      if (existingBiz) {
        setActiveBusinessId(existingBiz.id);
        setRoute('dashboard');
        if (supabaseClient.isConfigured()) await syncTenantFromSupabase(existingBiz.id);
      } else {
        setActiveBusinessId(null);
        setRoute('onboarding');
      }
      notify(
        'success',
        `Authenticated (${result.mode === 'supabase_live' ? 'Supabase Live Auth' : 'Workspace Session'})`
      );
    } catch (err: any) {
      notify('error', err.message || 'Authentication failed');
    } finally {
      setLoading(false);
    }
  };

  const handleCreateBusiness = async (e: React.FormEvent<HTMLFormElement>) => {
    e.preventDefault();
    if (!currentUser) return;
    const fd = new FormData(e.currentTarget);
    const name = String(fd.get('name') || '').trim();
    const industry = String(fd.get('industry') || '').trim();
    const phone = String(fd.get('phone') || '').trim();
    const currency = String(fd.get('currency') || 'INR');
    const timezone = String(fd.get('timezone') || 'Asia/Kolkata');

    if (!name || !industry || !phone) {
      notify('error', 'Business name, industry, and contact phone are required.');
      return;
    }

    setLoading(true);
    try {
      const bizId = `biz_${crypto.randomUUID().slice(0, 12)}`;
      const newBusiness: BusinessWorkspace = {
        id: bizId,
        owner_id: currentUser.id,
        name,
        slug: `${name.toLowerCase().replace(/[^a-z0-9]+/g, '-')}-${bizId.slice(-4)}`,
        industry,
        phone,
        email: currentUser.email,
        currency,
        timezone,
        whatsapp_mode: 'click_to_chat',
        subscription_tier: 'starter',
        subscription_status: 'trialing',
        trial_ends_at: new Date(Date.now() + 14 * 86400000).toISOString(),
        created_at: new Date().toISOString()
      };

      if (supabaseClient.isConfigured()) {
        await supabaseClient.insert('businesses', newBusiness as unknown as Record<string, unknown>);
      }

      // Provision default WhatsApp message templates for this isolated business
      const defaultTemplates: WhatsAppTemplate[] = [
        {
          id: `tpl_${crypto.randomUUID().slice(0, 8)}`,
          business_id: bizId,
          name: 'Appointment Reminder',
          category: 'appointment_reminder',
          body: 'Hi {{customer_name}}, this is a friendly reminder from {{business_name}} about your upcoming appointment on {{date}}. Reply YES to confirm!',
          created_at: new Date().toISOString()
        },
        {
          id: `tpl_${crypto.randomUUID().slice(0, 8)}`,
          business_id: bizId,
          name: 'Membership Renewal Alert',
          category: 'membership_renewal',
          body: 'Hello {{customer_name}}, your {{plan_name}} at {{business_name}} is due for renewal on {{date}}. Renew today to enjoy uninterrupted access!',
          created_at: new Date().toISOString()
        },
        {
          id: `tpl_${crypto.randomUUID().slice(0, 8)}`,
          business_id: bizId,
          name: 'Payment Receipt Confirmation',
          category: 'payment_receipt',
          body: 'Thank you {{customer_name}}! We have received your payment of {{amount}} at {{business_name}} on {{date}}.',
          created_at: new Date().toISOString()
        }
      ];

      setBusinesses((prev) => [...prev, newBusiness]);
      setWaTemplates((prev) => [...prev, ...defaultTemplates]);
      setCurrentUser({ ...currentUser, business_id: bizId });
      setActiveBusinessId(bizId);
      setRoute('dashboard');
      notify('success', `Isolated workspace "${name}" provisioned successfully!`);
    } catch (err: any) {
      notify('error', err.message || 'Failed to provision workspace');
    } finally {
      setLoading(false);
    }
  };

  const handleSignOut = () => {
    setCurrentUser(null);
    setActiveBusinessId(null);
    setRoute('landing');
    notify('success', 'Signed out securely.');
  };

  // --------------------------------------------------------------------------
  // REAL-TIME COMPUTED DASHBOARD & ANALYTICS METRICS (ZERO FAKE NUMBERS)
  // --------------------------------------------------------------------------

  const dashboardMetrics = useMemo(() => {
    const totalCustomers = tenantCustomers.length;
    const activeCustomers = tenantCustomers.filter((c) => c.status === 'active').length;
    const activeMemberships = tenantMemberships.filter((m) => m.status === 'active').length;
    const totalRevenue = tenantPayments
      .filter((p) => p.status === 'paid')
      .reduce((acc, p) => acc + p.amount, 0);
    const pendingRevenue = tenantPayments
      .filter((p) => p.status === 'pending')
      .reduce((acc, p) => acc + p.amount, 0);
    const upcomingAppointments = tenantAppointments.filter((a) => a.status === 'scheduled').length;
    const openFollowUps = tenantFollowUps.filter((f) => !f.completed).length;
    const remindersSent = tenantReminders.length;

    return {
      totalCustomers,
      activeCustomers,
      activeMemberships,
      totalRevenue,
      pendingRevenue,
      upcomingAppointments,
      openFollowUps,
      remindersSent
    };
  }, [tenantCustomers, tenantMemberships, tenantPayments, tenantAppointments, tenantFollowUps, tenantReminders]);

  // --------------------------------------------------------------------------
  // VIEW RENDERERS BY ROUTE
  // --------------------------------------------------------------------------

  // === ROUTE 1: PUBLIC SAAS LANDING PAGE ===
  if (route === 'landing') {
    return (
      <div className="min-h-screen bg-slate-50 text-slate-900 font-sans">
        {/* Top Navbar */}
        <header className="sticky top-0 z-30 bg-white/90 backdrop-blur-md border-b border-slate-200">
          <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between">
            <div className="flex items-center gap-2.5">
              <div className="w-9 h-9 rounded-xl bg-indigo-600 text-white flex items-center justify-center font-bold shadow-sm">
                SD
              </div>
              <div>
                <span className="font-bold text-lg tracking-tight text-slate-900">Smart Desk Pro</span>
                <span className="ml-2 text-[11px] font-semibold uppercase tracking-wider px-2 py-0.5 rounded-full bg-indigo-50 text-indigo-700 border border-indigo-200">
                  Multi-Tenant SaaS
                </span>
              </div>
            </div>
            <div className="flex items-center gap-3">
              <button
                onClick={() => setShowSchemaModal(true)}
                className="hidden sm:inline-flex items-center gap-1.5 px-3 py-2 rounded-xl text-xs font-medium text-slate-700 bg-slate-100 hover:bg-slate-200 transition"
              >
                <Database className="w-3.5 h-3.5 text-indigo-600" />
                Supabase RLS Schema
              </button>
              <button
                onClick={() => {
                  setAuthMode('signin');
                  setRoute('auth');
                }}
                className="px-4 py-2 rounded-xl text-sm font-medium text-slate-700 hover:bg-slate-100 transition"
              >
                Sign In
              </button>
              <button
                onClick={() => {
                  setAuthMode('signup');
                  setRoute('auth');
                }}
                className="px-4 py-2 rounded-xl text-sm font-semibold bg-indigo-600 text-white hover:bg-indigo-700 transition shadow-sm"
              >
                Start Workspace
              </button>
            </div>
          </div>
        </header>

        {/* Hero Section */}
        <section className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 pt-16 pb-20">
          <div className="max-w-3xl mx-auto text-center">
            <div className="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-indigo-50 border border-indigo-200 text-indigo-700 text-xs font-semibold mb-6">
              <ShieldCheck className="w-4 h-4" />
              Row-Level Security • Isolated Workspaces • WhatsApp Automation Ready
            </div>
            <h1 className="text-4xl sm:text-5xl font-extrabold tracking-tight text-slate-900 leading-tight">
              Run Your Entire Service & Membership Business from One Isolated Desk
            </h1>
            <p className="mt-5 text-lg text-slate-600 leading-relaxed">
              Smart Desk Pro unifies customer CRM, recurring memberships, payment ledgers, appointments, and Click-to-WhatsApp reminders—backed by multi-tenant Supabase Row-Level Security.
            </p>
            <div className="mt-8 flex flex-col sm:flex-row items-center justify-center gap-3">
              <button
                onClick={() => {
                  setAuthMode('signup');
                  setRoute('auth');
                }}
                className="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl bg-indigo-600 text-white font-semibold hover:bg-indigo-700 transition shadow-md"
              >
                Create Business Workspace
                <ChevronRight className="w-4 h-4" />
              </button>
              <button
                onClick={() => setShowSchemaModal(true)}
                className="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl bg-white text-slate-800 font-semibold border border-slate-300 hover:bg-slate-50 transition"
              >
                <Database className="w-4 h-4 text-indigo-600" />
                Inspect PostgreSQL + RLS SQL
              </button>
            </div>
          </div>

          {/* Architecture Highlights Grid */}
          <div className="mt-16 grid grid-cols-1 md:grid-cols-3 gap-6">
            {[
              {
                icon: <Lock className="w-5 h-5 text-indigo-600" />,
                title: 'Strict Tenant Isolation (RLS)',
                desc: 'Every customer, payment, membership, and reminder row is scoped to a unique business_id enforced by Supabase RLS policies.'
              },
              {
                icon: <MessageSquare className="w-5 h-5 text-emerald-600" />,
                title: 'WhatsApp Reminder Engine',
                desc: 'Launch personalized Click-to-WhatsApp reminders with dynamic variables today, and upgrade seamlessly to official Cloud API webhooks.'
              },
              {
                icon: <BarChart3 className="w-5 h-5 text-amber-600" />,
                title: 'Real-Time Ledgers & Analytics',
                desc: 'Zero hardcoded numbers. Every metric, renewal alert, and cashflow report computes live from your verified business database records.'
              }
            ].map((item, idx) => (
              <div key={idx} className="bg-white p-6 rounded-2xl border border-slate-200 shadow-xs">
                <div className="w-10 h-10 rounded-xl bg-slate-50 border border-slate-200 flex items-center justify-center mb-4">
                  {item.icon}
                </div>
                <h3 className="font-semibold text-slate-900 text-base">{item.title}</h3>
                <p className="text-sm text-slate-600 mt-2 leading-relaxed">{item.desc}</p>
              </div>
            ))}
          </div>

          {/* SaaS Pricing Preview */}
          <div className="mt-20">
            <div className="text-center mb-10">
              <h2 className="text-2xl sm:text-3xl font-bold text-slate-900">Transparent SaaS Tiers</h2>
              <p className="text-sm text-slate-500 mt-1">14-day workspace trial included. Razorpay gateway ready.</p>
            </div>
            <div className="grid grid-cols-1 md:grid-cols-3 gap-6">
              {SAAS_PLANS.map((plan) => (
                <div
                  key={plan.id}
                  className={`bg-white rounded-2xl p-6 border ${
                    plan.id === 'growth' ? 'border-indigo-600 ring-2 ring-indigo-600/10' : 'border-slate-200'
                  } flex flex-col justify-between`}
                >
                  <div>
                    <div className="flex items-center justify-between">
                      <h3 className="font-bold text-lg text-slate-900">{plan.name}</h3>
                      {plan.id === 'growth' && <Badge variant="indigo">Most Popular</Badge>}
                    </div>
                    <div className="mt-4 flex items-baseline gap-1">
                      <span className="text-3xl font-extrabold text-slate-900">
                        ₹{plan.monthly_price_inr.toLocaleString()}
                      </span>
                      <span className="text-sm text-slate-500">/month</span>
                    </div>
                    <ul className="mt-6 space-y-2.5">
                      {plan.features.map((feat, i) => (
                        <li key={i} className="flex items-start gap-2 text-sm text-slate-600">
                          <CheckCircle2 className="w-4 h-4 text-emerald-600 shrink-0 mt-0.5" />
                          <span>{feat}</span>
                        </li>
                      ))}
                    </ul>
                  </div>
                  <button
                    onClick={() => {
                      setAuthMode('signup');
                      setRoute('auth');
                    }}
                    className="mt-8 w-full py-2.5 px-4 rounded-xl bg-slate-900 text-white text-sm font-semibold hover:bg-slate-800 transition"
                  >
                    Provision {plan.name}
                  </button>
                </div>
              ))}
            </div>
          </div>
        </section>

        {/* SQL Schema Modal */}
        <Modal
          open={showSchemaModal}
          onClose={() => setShowSchemaModal(false)}
          title="Supabase PostgreSQL + RLS Multi-Tenant Schema"
          subtitle="Copy and execute this DDL script inside your Supabase SQL Editor."
        >
          <div className="space-y-3">
            <div className="flex justify-end">
              <button
                onClick={() => {
                  navigator.clipboard?.writeText(SUPABASE_SCHEMA_SQL);
                  notify('success', 'SQL schema copied to clipboard!');
                }}
                className="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-lg bg-indigo-50 text-indigo-700 text-xs font-semibold hover:bg-indigo-100"
              >
                <Copy className="w-3.5 h-3.5" />
                Copy Full SQL
              </button>
            </div>
            <pre className="p-3.5 rounded-xl bg-slate-950 text-slate-100 text-xs overflow-x-auto max-h-96 font-mono leading-relaxed">
              {SUPABASE_SCHEMA_SQL}
            </pre>
          </div>
        </Modal>
      </div>
    );
  }

  // === ROUTE 2: AUTHENTICATION (SIGN IN / SIGN UP + OPTIONAL SUPABASE CREDENTIALS) ===
  if (route === 'auth') {
    return (
      <div className="min-h-screen bg-slate-50 flex flex-col justify-center py-12 px-4 sm:px-6 lg:px-8">
        <div className="sm:mx-auto sm:w-full sm:max-w-md">
          <button
            onClick={() => setRoute('landing')}
            className="mx-auto flex items-center gap-2 text-slate-600 hover:text-slate-900 text-sm mb-6"
          >
            ← Back to Smart Desk Pro
          </button>
          <div className="bg-white py-8 px-6 shadow-xl rounded-2xl border border-slate-200 sm:px-10">
            <div className="flex items-center gap-2.5 mb-6">
              <div className="w-9 h-9 rounded-xl bg-indigo-600 text-white flex items-center justify-center font-bold">
                SD
              </div>
              <div>
                <h2 className="text-xl font-bold text-slate-900">
                  {authMode === 'signup' ? 'Create Your SaaS Account' : 'Sign In to Workspace'}
                </h2>
                <p className="text-xs text-slate-500">Multi-tenant isolated authentication</p>
              </div>
            </div>

            <form onSubmit={handleAuthSubmit} className="space-y-4">
              {authMode === 'signup' && (
                <div>
                  <label className="block text-xs font-semibold text-slate-700 uppercase tracking-wider mb-1">
                    Full Name
                  </label>
                  <input
                    name="full_name"
                    type="text"
                    required
                    placeholder="Aarav Sharma"
                    className="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm focus:ring-2 focus:ring-indigo-500 focus:border-indigo-500 outline-none"
                  />
                </div>
              )}

              <div>
                <label className="block text-xs font-semibold text-slate-700 uppercase tracking-wider mb-1">
                  Work Email
                </label>
                <input
                  name="email"
                  type="email"
                  required
                  placeholder="founder@yourbusiness.com"
                  className="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm focus:ring-2 focus:ring-indigo-500 focus:border-indigo-500 outline-none"
                />
                <p className="text-[11px] text-slate-400 mt-1">
                  Tip: Use <code className="text-indigo-600">admin@smartdeskpro.io</code> to unlock Platform Super Admin view.
                </p>
              </div>

              <div>
                <label className="block text-xs font-semibold text-slate-700 uppercase tracking-wider mb-1">
                  Password
                </label>
                <input
                  name="password"
                  type="password"
                  required
                  minLength={6}
                  placeholder="••••••••"
                  className="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm focus:ring-2 focus:ring-indigo-500 focus:border-indigo-500 outline-none"
                />
              </div>

              {/* Optional Live Supabase Project Connection */}
              <details className="bg-slate-50 p-3 rounded-xl border border-slate-200 text-xs">
                <summary className="font-semibold text-slate-700 cursor-pointer flex items-center gap-1.5">
                  <Database className="w-3.5 h-3.5 text-indigo-600" />
                  Connect Live Supabase Project (Optional)
                </summary>
                <div className="mt-3 space-y-2.5">
                  <input
                    type="url"
                    value={sbConfig.url}
                    onChange={(e) => {
                      const url = e.target.value;
                      setSbConfig((prev) => ({ ...prev, url }));
                      supabaseClient.configure(url, sbConfig.anonKey);
                    }}
                    placeholder="https://xyzcompany.supabase.co"
                    className="w-full px-3 py-2 rounded-lg border border-slate-300 bg-white text-xs"
                  />
                  <input
                    type="password"
                    value={sbConfig.anonKey}
                    onChange={(e) => {
                      const anonKey = e.target.value;
                      setSbConfig((prev) => ({ ...prev, anonKey }));
                      supabaseClient.configure(sbConfig.url, anonKey);
                    }}
                    placeholder="Supabase Public Anon Key (eyJ...)"
                    className="w-full px-3 py-2 rounded-lg border border-slate-300 bg-white text-xs"
                  />
                  <p className="text-[11px] text-slate-500">
                    Leave blank to run with zero-setup isolated workspace persistence in this session.
                  </p>
                </div>
              </details>

              <button
                type="submit"
                disabled={loading}
                className="w-full py-2.5 px-4 rounded-xl bg-indigo-600 text-white font-semibold text-sm hover:bg-indigo-700 transition shadow-sm disabled:opacity-50"
              >
                {loading ? 'Authenticating...' : authMode === 'signup' ? 'Continue to Business Onboarding' : 'Sign In'}
              </button>
            </form>

            <div className="mt-5 pt-4 border-t border-slate-100 text-center">
              <button
                onClick={() => setAuthMode(authMode === 'signup' ? 'signin' : 'signup')}
                className="text-xs font-medium text-indigo-600 hover:text-indigo-800"
              >
                {authMode === 'signup'
                  ? 'Already have an account? Sign In'
                  : 'New to Smart Desk Pro? Create an Account'}
              </button>
            </div>
          </div>
        </div>
      </div>
    );
  }

  // === ROUTE 3: BUSINESS ONBOARDING (PROVISIONS ISOLATED TENANT WORKSPACE) ===
  if (route === 'onboarding') {
    return (
      <div className="min-h-screen bg-slate-50 flex flex-col justify-center py-12 px-4 sm:px-6 lg:px-8">
        <div className="sm:mx-auto sm:w-full sm:max-w-xl bg-white p-8 rounded-2xl shadow-xl border border-slate-200">
          <div className="flex items-center justify-between mb-6">
            <div className="flex items-center gap-3">
              <div className="w-10 h-10 rounded-xl bg-indigo-600 text-white flex items-center justify-center">
                <Building2 className="w-5 h-5" />
              </div>
              <div>
                <h2 className="text-xl font-bold text-slate-900">Provision Your Business Workspace</h2>
                <p className="text-xs text-slate-500">
                  Creates a unique <code className="text-indigo-600">business_id</code> with isolated RLS tables
                </p>
              </div>
            </div>
            <button onClick={handleSignOut} className="text-xs text-slate-500 hover:text-slate-800">
              Sign Out
            </button>
          </div>

          <form onSubmit={handleCreateBusiness} className="space-y-4">
            <div>
              <label className="block text-xs font-semibold text-slate-700 uppercase mb-1">
                Business / Studio / Clinic Name *
              </label>
              <input
                name="name"
                required
                placeholder="e.g., Apex Fitness & Wellness Studio"
                className="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm focus:ring-2 focus:ring-indigo-500 outline-none"
              />
            </div>

            <div className="grid grid-cols-1 sm:grid-cols-2 gap-4">
              <div>
                <label className="block text-xs font-semibold text-slate-700 uppercase mb-1">Industry Vertical *</label>
                <select
                  name="industry"
                  required
                  className="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm bg-white focus:ring-2 focus:ring-indigo-500 outline-none"
                >
                  <option value="Fitness & Gym">Fitness & Gym</option>
                  <option value="Clinic & Healthcare">Clinic & Healthcare</option>
                  <option value="Salon & Spa">Salon & Spa</option>
                  <option value="Coaching & Academy">Coaching & Academy</option>
                  <option value="Coworking Space">Coworking Space</option>
                  <option value="Consulting & Agency">Consulting & Agency</option>
                </select>
              </div>
              <div>
                <label className="block text-xs font-semibold text-slate-700 uppercase mb-1">
                  Business WhatsApp Phone *
                </label>
                <input
                  name="phone"
                  required
                  placeholder="+91 98765 43210"
                  className="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm focus:ring-2 focus:ring-indigo-500 outline-none"
                />
              </div>
            </div>

            <div className="grid grid-cols-1 sm:grid-cols-2 gap-4">
              <div>
                <label className="block text-xs font-semibold text-slate-700 uppercase mb-1">Billing Currency</label>
                <select
                  name="currency"
                  defaultValue="INR"
                  className="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm bg-white"
                >
                  <option value="INR">INR (₹) — Indian Rupee</option>
                  <option value="USD">USD ($) — US Dollar</option>
                  <option value="EUR">EUR (€) — Euro</option>
                  <option value="GBP">GBP (£) — British Pound</option>
                </select>
              </div>
              <div>
                <label className="block text-xs font-semibold text-slate-700 uppercase mb-1">Timezone</label>
                <select
                  name="timezone"
                  defaultValue="Asia/Kolkata"
                  className="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm bg-white"
                >
                  <option value="Asia/Kolkata">Asia/Kolkata (IST)</option>
                  <option value="UTC">UTC</option>
                  <option value="America/New_York">America/New_York (EST)</option>
                  <option value="Europe/London">Europe/London (GMT)</option>
                </select>
              </div>
            </div>

            <div className="p-3.5 rounded-xl bg-indigo-50/70 border border-indigo-100 text-xs text-indigo-900 flex items-start gap-2.5">
              <ShieldCheck className="w-4 h-4 text-indigo-600 shrink-0 mt-0.5" />
              <span>
                Your workspace starts with <strong>zero dummy records</strong>, a 14-day Starter trial, and pre-configured WhatsApp reminder templates.
              </span>
            </div>

            <button
              type="submit"
              disabled={loading}
              className="w-full py-3 px-4 rounded-xl bg-indigo-600 text-white font-semibold text-sm hover:bg-indigo-700 transition shadow-sm"
            >
              {loading ? 'Provisioning Tenant...' : 'Launch Isolated Workspace'}
            </button>
          </form>
        </div>
      </div>
    );
  }

  // --------------------------------------------------------------------------
  // AUTHENTICATED SAAS WORKSPACE SHELL (PHASES 2–6)
  // --------------------------------------------------------------------------

  const navItems: Array<{ id: AppRoute; label: string; icon: React.ReactNode; badge?: number }> = [
    { id: 'dashboard', label: 'Dashboard', icon: <LayoutDashboard className="w-4 h-4" /> },
    { id: 'customers', label: 'Customers', icon: <Users className="w-4 h-4" />, badge: tenantCustomers.length },
    { id: 'memberships', label: 'Memberships', icon: <Crown className="w-4 h-4" />, badge: tenantMemberships.length },
    { id: 'payments', label: 'Payments', icon: <CreditCard className="w-4 h-4" /> },
    { id: 'appointments', label: 'Appointments & Follow-Ups', icon: <Calendar className="w-4 h-4" /> },
    { id: 'whatsapp', label: 'WhatsApp Reminders', icon: <MessageSquare className="w-4 h-4" /> },
    { id: 'reports', label: 'Reports & Analytics', icon: <BarChart3 className="w-4 h-4" /> },
    { id: 'billing', label: 'SaaS Subscription', icon: <Sparkles className="w-4 h-4" /> },
    { id: 'settings', label: 'Workspace Settings', icon: <Settings className="w-4 h-4" /> }
  ];

  if (currentUser?.role === 'super_admin') {
    navItems.push({ id: 'super_admin', label: 'Platform Super Admin', icon: <ShieldCheck className="w-4 h-4" /> });
  }

  return (
    <div className="min-h-screen bg-slate-50 text-slate-900 flex flex-col lg:flex-row">
      {/* Toast Notification Banner */}
      {toast && (
        <div
          className={`fixed bottom-5 right-5 z-50 flex items-center gap-2.5 px-4 py-3 rounded-xl shadow-lg border text-sm font-medium ${
            toast.type === 'success'
              ? 'bg-emerald-950 text-emerald-50 border-emerald-800'
              : 'bg-rose-950 text-rose-50 border-rose-800'
          }`}
        >
          {toast.type === 'success' ? (
            <CheckCircle2 className="w-4 h-4 text-emerald-400 shrink-0" />
          ) : (
            <AlertCircle className="w-4 h-4 text-rose-400 shrink-0" />
          )}
          <span>{toast.message}</span>
        </div>
      )}

      {/* Mobile Header */}
      <div className="lg:hidden sticky top-0 z-30 bg-white border-b border-slate-200 px-4 h-14 flex items-center justify-between">
        <div className="flex items-center gap-2">
          <div className="w-8 h-8 rounded-lg bg-indigo-600 text-white flex items-center justify-center font-bold text-sm">
            SD
          </div>
          <span className="font-bold text-sm truncate max-w-[180px]">{activeBusiness?.name || 'Smart Desk Pro'}</span>
        </div>
        <button
          onClick={() => setMobileMenuOpen(!mobileMenuOpen)}
          className="p-2 rounded-lg text-slate-600 hover:bg-slate-100"
        >
          {mobileMenuOpen ? <X className="w-5 h-5" /> : <Menu className="w-5 h-5" />}
        </button>
      </div>

      {/* Left Sidebar Navigation */}
      <aside
        className={`${
          mobileMenuOpen ? 'fixed inset-0 z-40 block' : 'hidden'
        } lg:block lg:w-68 lg:shrink-0 bg-white border-r border-slate-200 flex flex-col justify-between`}
      >
        <div className="p-4">
          {/* Brand & Tenant Switcher */}
          <div className="flex items-center justify-between mb-4">
            <div className="flex items-center gap-2.5">
              <div className="w-9 h-9 rounded-xl bg-indigo-600 text-white flex items-center justify-center font-bold shadow-xs">
                SD
              </div>
              <div>
                <div className="font-bold text-sm text-slate-900 leading-tight">Smart Desk Pro</div>
                <div className="text-[11px] text-slate-500 flex items-center gap-1">
                  <Lock className="w-3 h-3 text-emerald-600" />
                  RLS Tenant Isolated
                </div>
              </div>
            </div>
            {mobileMenuOpen && (
              <button onClick={() => setMobileMenuOpen(false)} className="lg:hidden p-1.5 text-slate-500">
                <X className="w-5 h-5" />
              </button>
            )}
          </div>

          {/* Active Workspace Card */}
          {activeBusiness && (
            <div className="p-3 rounded-xl bg-slate-50 border border-slate-200 mb-5">
              <div className="flex items-center justify-between">
                <span className="text-[10px] font-bold uppercase tracking-wider text-slate-400">Workspace</span>
                <Badge variant="indigo">{activeBusiness.subscription_tier}</Badge>
              </div>
              <div className="font-semibold text-sm text-slate-900 mt-1 truncate">{activeBusiness.name}</div>
              <div className="text-[11px] font-mono text-slate-500 mt-0.5 truncate">ID: {activeBusiness.id}</div>
              <button
                onClick={() => setRoute('onboarding')}
                className="mt-2 text-[11px] font-medium text-indigo-600 hover:text-indigo-800 flex items-center gap-1"
              >
                <Plus className="w-3 h-3" /> New Isolated Business
              </button>
            </div>
          )}

          {/* Navigation Links */}
          <nav className="space-y-1">
            {navItems.map((item) => {
              const active = route === item.id;
              return (
                <button
                  key={item.id}
                  onClick={() => {
                    setRoute(item.id);
                    setMobileMenuOpen(false);
                  }}
                  className={`w-full flex items-center justify-between px-3 py-2.5 rounded-xl text-sm font-medium transition ${
                    active
                      ? 'bg-indigo-600 text-white shadow-xs'
                      : 'text-slate-600 hover:bg-slate-100 hover:text-slate-900'
                  }`}
                >
                  <span className="flex items-center gap-2.5">
                    {item.icon}
                    {item.label}
                  </span>
                  {typeof item.badge === 'number' && item.badge > 0 && (
                    <span
                      className={`text-[11px] px-2 py-0.5 rounded-full font-semibold ${
                        active ? 'bg-white/20 text-white' : 'bg-slate-200/70 text-slate-700'
                      }`}
                    >
                      {item.badge}
                    </span>
                  )}
                </button>
              );
            })}
          </nav>
        </div>

        {/* Bottom User & Schema Controls */}
        <div className="p-4 border-t border-slate-100 space-y-2">
          <button
            onClick={() => setShowSchemaModal(true)}
            className="w-full flex items-center justify-center gap-2 px-3 py-2 rounded-xl text-xs font-semibold bg-slate-100 text-slate-700 hover:bg-slate-200 transition"
          >
            <Database className="w-3.5 h-3.5 text-indigo-600" />
            View PostgreSQL RLS SQL
          </button>
          <div className="flex items-center justify-between pt-2">
            <div className="truncate pr-2">
              <div className="text-xs font-semibold text-slate-900 truncate">{currentUser?.full_name}</div>
              <div className="text-[11px] text-slate-500 truncate">{currentUser?.email}</div>
            </div>
            <button
              onClick={handleSignOut}
              title="Sign Out"
              className="p-2 rounded-lg text-slate-400 hover:text-rose-600 hover:bg-rose-50 transition"
            >
              <LogOut className="w-4 h-4" />
            </button>
          </div>
        </div>
      </aside>

      {/* Main Content Area */}
      <main className="flex-1 min-w-0 p-4 sm:p-6 lg:p-8 max-w-7xl mx-auto w-full">
        {/* PHASE 2A: REAL-TIME DASHBOARD */}
        {route === 'dashboard' && activeBusiness && (
          <DashboardView
            business={activeBusiness}
            metrics={dashboardMetrics}
            customers={tenantCustomers}
            appointments={tenantAppointments}
            followUps={tenantFollowUps}
            payments={tenantPayments}
            onNavigate={setRoute}
          />
        )}

        {/* PHASE 2B: CUSTOMER MANAGEMENT (CRM CRUD) */}
        {route === 'customers' && activeBusiness && (
          <CustomersView
            business={activeBusiness}
            customers={tenantCustomers}
            onAddCustomer={async (payload) => {
              const newCust: Customer = {
                ...payload,
                id: `cust_${crypto.randomUUID().slice(0, 10)}`,
                business_id: activeBusiness.id,
                total_spent: 0,
                last_visit_at: null,
                created_at: new Date().toISOString()
              };
              if (supabaseClient.isConfigured()) {
                await supabaseClient.insert('customers', newCust as unknown as Record<string, unknown>);
              }
              setCustomers((prev) => [newCust, ...prev]);
              notify('success', `Customer "${newCust.full_name}" saved to workspace.`);
            }}
            onUpdateCustomer={async (id, updates) => {
              if (supabaseClient.isConfigured()) {
                await supabaseClient.update('customers', id, activeBusiness.id, updates);
              }
              setCustomers((prev) =>
                prev.map((c) => (c.id === id && c.business_id === activeBusiness.id ? { ...c, ...updates } : c))
              );
              notify('success', 'Customer record updated.');
            }}
            onDeleteCustomer={async (id) => {
              if (supabaseClient.isConfigured()) {
                await supabaseClient.remove('customers', id, activeBusiness.id);
              }
              setCustomers((prev) => prev.filter((c) => !(c.id === id && c.business_id === activeBusiness.id)));
              notify('success', 'Customer deleted from workspace.');
            }}
            onQuickWhatsApp={() => setRoute('whatsapp')}
          />
        )}

        {/* PHASE 3A: MEMBERSHIPS & PLANS */}
        {route === 'memberships' && activeBusiness && (
          <MembershipsView
            business={activeBusiness}
            customers={tenantCustomers}
            plans={tenantPlans}
            memberships={tenantMemberships}
            onCreatePlan={async (planInput) => {
              const newPlan: MembershipPlan = {
                ...planInput,
                id: `plan_${crypto.randomUUID().slice(0, 8)}`,
                business_id: activeBusiness.id,
                is_active: true,
                created_at: new Date().toISOString()
              };
              if (supabaseClient.isConfigured()) {
                await supabaseClient.insert('membership_plans', newPlan as unknown as Record<string, unknown>);
              }
              setPlans((prev) => [newPlan, ...prev]);
              notify('success', `Membership plan "${newPlan.name}" created.`);
            }}
            onAssignMembership={async (customerId, planId, startDate, autoRenew, recordPaymentNow) => {
              const plan = tenantPlans.find((p) => p.id === planId);
              if (!plan) return;
              const start = new Date(startDate);
              const end = new Date(start.getTime() + plan.duration_days * 86400000);
              const memId = `mem_${crypto.randomUUID().slice(0, 8)}`;

              const newMem: CustomerMembership = {
                id: memId,
                business_id: activeBusiness.id,
                customer_id: customerId,
                plan_id: planId,
                start_date: start.toISOString().slice(0, 10),
                end_date: end.toISOString().slice(0, 10),
                status: 'active',
                auto_renew: autoRenew,
                created_at: new Date().toISOString()
              };

              if (supabaseClient.isConfigured()) {
                await supabaseClient.insert('customer_memberships', newMem as unknown as Record<string, unknown>);
              }
              setMemberships((prev) => [newMem, ...prev]);

              if (recordPaymentNow && plan.price > 0) {
                const payRecord: PaymentRecord = {
                  id: `pay_${crypto.randomUUID().slice(0, 8)}`,
                  business_id: activeBusiness.id,
                  customer_id: customerId,
                  membership_id: memId,
                  amount: plan.price,
                  method: 'upi',
                  status: 'paid',
                  reference_id: `INV-${Date.now().toString().slice(-6)}`,
                  notes: `Membership enrollment: ${plan.name}`,
                  paid_at: new Date().toISOString(),
                  created_at: new Date().toISOString()
                };
                if (supabaseClient.isConfigured()) {
                  await supabaseClient.insert('payments', payRecord as unknown as Record<string, unknown>);
                }
                setPayments((prev) => [payRecord, ...prev]);
                setCustomers((prev) =>
                  prev.map((c) =>
                    c.id === customerId && c.business_id === activeBusiness.id
                      ? { ...c, total_spent: c.total_spent + plan.price }
                      : c
                  )
                );
              }
              notify('success', 'Customer assigned to membership plan.');
            }}
          />
        )}

        {/* PHASE 3B: PAYMENTS LEDGER */}
        {route === 'payments' && activeBusiness && (
          <PaymentsView
            business={activeBusiness}
            customers={tenantCustomers}
            payments={tenantPayments}
            onRecordPayment={async (payInput) => {
              const newPay: PaymentRecord = {
                ...payInput,
                id: `pay_${crypto.randomUUID().slice(0, 8)}`,
                business_id: activeBusiness.id,
                paid_at: new Date().toISOString(),
                created_at: new Date().toISOString()
              };
              if (supabaseClient.isConfigured()) {
                await supabaseClient.insert('payments', newPay as unknown as Record<string, unknown>);
              }
              setPayments((prev) => [newPay, ...prev]);
              if (newPay.status === 'paid') {
                setCustomers((prev) =>
                  prev.map((c) =>
                    c.id === newPay.customer_id && c.business_id === activeBusiness.id
                      ? { ...c, total_spent: c.total_spent + newPay.amount }
                      : c
                  )
                );
              }
              notify('success', 'Payment recorded in ledger.');
            }}
            onUpdatePaymentStatus={async (id, status) => {
              if (supabaseClient.isConfigured()) {
                await supabaseClient.update('payments', id, activeBusiness.id, { status });
              }
              setPayments((prev) =>
                prev.map((p) => (p.id === id && p.business_id === activeBusiness.id ? { ...p, status } : p))
              );
              notify('success', `Payment status marked as ${status}.`);
            }}
          />
        )}

        {/* PHASE 4A: APPOINTMENTS & FOLLOW-UPS */}
        {route === 'appointments' && activeBusiness && (
          <AppointmentsAndFollowUpsView
            business={activeBusiness}
            customers={tenantCustomers}
            appointments={tenantAppointments}
            followUps={tenantFollowUps}
            onCreateAppointment={async (appInput) => {
              const newApp: Appointment = {
                ...appInput,
                id: `apt_${crypto.randomUUID().slice(0, 8)}`,
                business_id: activeBusiness.id,
                status: 'scheduled',
                created_at: new Date().toISOString()
              };
              if (supabaseClient.isConfigured()) {
                await supabaseClient.insert('appointments', newApp as unknown as Record<string, unknown>);
              }
              setAppointments((prev) => [newApp, ...prev]);
              notify('success', 'Appointment scheduled.');
            }}
            onUpdateAppointmentStatus={async (id, status) => {
              if (supabaseClient.isConfigured()) {
                await supabaseClient.update('appointments', id, activeBusiness.id, { status });
              }
              setAppointments((prev) =>
                prev.map((a) => (a.id === id && a.business_id === activeBusiness.id ? { ...a, status } : a))
              );
              notify('success', `Appointment updated to ${status}.`);
            }}
            onCreateFollowUp={async (fuInput) => {
              const newFu: FollowUpTask = {
                ...fuInput,
                id: `fu_${crypto.randomUUID().slice(0, 8)}`,
                business_id: activeBusiness.id,
                completed: false,
                created_at: new Date().toISOString()
              };
              if (supabaseClient.isConfigured()) {
                await supabaseClient.insert('follow_ups', newFu as unknown as Record<string, unknown>);
              }
              setFollowUps((prev) => [newFu, ...prev]);
              notify('success', 'Follow-up task added.');
            }}
            onToggleFollowUp={async (id, completed) => {
              if (supabaseClient.isConfigured()) {
                await supabaseClient.update('follow_ups', id, activeBusiness.id, { completed });
              }
              setFollowUps((prev) =>
                prev.map((f) => (f.id === id && f.business_id === activeBusiness.id ? { ...f, completed } : f))
              );
            }}
          />
        )}

        {/* PHASE 4B: WHATSAPP REMINDERS & TEMPLATES */}
        {route === 'whatsapp' && activeBusiness && (
          <WhatsAppRemindersView
            business={activeBusiness}
            customers={tenantCustomers}
            templates={tenantTemplates}
            reminders={tenantReminders}
            onCreateTemplate={async (tplInput) => {
              const newTpl: WhatsAppTemplate = {
                ...tplInput,
                id: `tpl_${crypto.randomUUID().slice(0, 8)}`,
                business_id: activeBusiness.id,
                created_at: new Date().toISOString()
              };
              if (supabaseClient.isConfigured()) {
                await supabaseClient.insert('whatsapp_templates', newTpl as unknown as Record<string, unknown>);
              }
              setWaTemplates((prev) => [newTpl, ...prev]);
              notify('success', 'WhatsApp template saved.');
            }}
            onLogReminder={async (remInput, openWhatsAppLink) => {
              const customer = tenantCustomers.find((c) => c.id === remInput.customer_id);
              if (!customer) return;
              const newLog: ReminderLog = {
                ...remInput,
                id: `rem_${crypto.randomUUID().slice(0, 8)}`,
                business_id: activeBusiness.id,
                sent_at: openWhatsAppLink ? new Date().toISOString() : null,
                status: openWhatsAppLink ? 'sent_via_wa_link' : 'scheduled',
                created_at: new Date().toISOString()
              };
              if (supabaseClient.isConfigured()) {
                await supabaseClient.insert('reminder_logs', newLog as unknown as Record<string, unknown>);
              }
              setReminderLogs((prev) => [newLog, ...prev]);
              if (openWhatsAppLink) {
                const url = buildClickToWhatsAppUrl(customer.phone, remInput.rendered_message);
                window.open(url, '_blank', 'noopener,noreferrer');
                notify('success', `Opened WhatsApp chat for ${customer.full_name} & logged reminder.`);
              } else {
                notify('success', 'Reminder scheduled in queue.');
              }
            }}
          />
        )}

        {/* PHASE 5A: REPORTS & ANALYTICS */}
        {route === 'reports' && activeBusiness && (
          <ReportsAnalyticsView
            business={activeBusiness}
            customers={tenantCustomers}
            memberships={tenantMemberships}
            payments={tenantPayments}
            appointments={tenantAppointments}
            reminders={tenantReminders}
          />
        )}

        {/* PHASE 5B: BUSINESS & WHATSAPP API SETTINGS */}
        {route === 'settings' && activeBusiness && (
          <SettingsView
            business={activeBusiness}
            sbConfig={sbConfig}
            onUpdateBusiness={async (updates) => {
              if (supabaseClient.isConfigured()) {
                await supabaseClient.update('businesses', activeBusiness.id, activeBusiness.id, updates);
              }
              setBusinesses((prev) =>
                prev.map((b) => (b.id === activeBusiness.id ? { ...b, ...updates } : b))
              );
              notify('success', 'Workspace settings saved.');
            }}
            onUpdateSupabaseConfig={(cfg) => {
              setSbConfig(cfg);
              supabaseClient.configure(cfg.url, cfg.anonKey);
              if (cfg.url && cfg.anonKey && activeBusiness) {
                syncTenantFromSupabase(activeBusiness.id);
              }
            }}
          />
        )}

        {/* PHASE 6A: SAAS SUBSCRIPTION & RAZORPAY CHECKOUT ARCHITECTURE */}
        {route === 'billing' && activeBusiness && (
          <SubscriptionBillingView
            business={activeBusiness}
            orders={subscriptionOrders.filter((o) => o.business_id === activeBusiness.id)}
            onInitiateUpgradeOrder={(tier, cycle, amountInr) => {
              // Never simulates a fake paid status—creates a genuine pending gateway order
              const order = {
                id: `ord_rzp_${crypto.randomUUID().slice(0, 10)}`,
                business_id: activeBusiness.id,
                target_tier: tier,
                billing_cycle: cycle,
                amount_inr: amountInr,
                gateway: 'razorpay',
                status: 'pending_gateway_checkout' as const,
                created_at: new Date().toISOString()
              };
              setSubscriptionOrders((prev) => [order, ...prev]);
              notify(
                'success',
                `Created Razorpay-ready subscription order (${order.id}). Awaiting live gateway webhook verification.`
              );
            }}
          />
        )}

        {/* PHASE 6B: PLATFORM SUPER ADMIN DASHBOARD */}
        {route === 'super_admin' && currentUser?.role === 'super_admin' && (
          <SuperAdminView
            businesses={businesses}
            totalCustomersCount={customers.length}
            totalPaymentsVolume={payments.filter((p) => p.status === 'paid').reduce((s, p) => s + p.amount, 0)}
            onSwitchWorkspace={(bizId) => {
              setActiveBusinessId(bizId);
              setRoute('dashboard');
              notify('success', `Switched active tenant context to ${bizId}`);
            }}
          />
        )}
      </main>

      {/* Global SQL Schema Modal */}
      <Modal
        open={showSchemaModal}
        onClose={() => setShowSchemaModal(false)}
        title="Supabase PostgreSQL + RLS Multi-Tenant Schema"
        subtitle="Production SQL DDL with business_id isolation policies."
      >
        <div className="space-y-3">
          <div className="flex justify-end">
            <button
              onClick={() => {
                navigator.clipboard?.writeText(SUPABASE_SCHEMA_SQL);
                notify('success', 'SQL schema copied to clipboard!');
              }}
              className="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-lg bg-indigo-50 text-indigo-700 text-xs font-semibold hover:bg-indigo-100"
            >
              <Copy className="w-3.5 h-3.5" />
              Copy Full SQL
            </button>
          </div>
          <pre className="p-3.5 rounded-xl bg-slate-950 text-slate-100 text-xs overflow-x-auto max-h-96 font-mono leading-relaxed">
            {SUPABASE_SCHEMA_SQL}
          </pre>
        </div>
      </Modal>
    </div>
  );
}

// ============================================================================
// PHASE 2A: DASHBOARD VIEW COMPONENT
// ============================================================================

function DashboardView({
  business,
  metrics,
  customers,
  appointments,
  followUps,
  payments,
  onNavigate
}: {
  business: BusinessWorkspace;
  metrics: {
    totalCustomers: number;
    activeCustomers: number;
    activeMemberships: number;
    totalRevenue: number;
    pendingRevenue: number;
    upcomingAppointments: number;
    openFollowUps: number;
    remindersSent: number;
  };
  customers: Customer[];
  appointments: Appointment[];
  followUps: FollowUpTask[];
  payments: PaymentRecord[];
  onNavigate: (r: AppRoute) => void;
}) {
  const kpiCards = [
    {
      label: 'Total Customers',
      value: metrics.totalCustomers,
      sub: `${metrics.activeCustomers} active in workspace`,
      icon: <Users className="w-5 h-5 text-indigo-600" />,
      action: () => onNavigate('customers')
    },
    {
      label: 'Active Memberships',
      value: metrics.activeMemberships,
      sub: 'Recurring plan enrollments',
      icon: <Crown className="w-5 h-5 text-amber-600" />,
      action: () => onNavigate('memberships')
    },
    {
      label: 'Collected Revenue',
      value: formatCurrency(metrics.totalRevenue, business.currency),
      sub: `${formatCurrency(metrics.pendingRevenue, business.currency)} pending`,
      icon: <CreditCard className="w-5 h-5 text-emerald-600" />,
      action: () => onNavigate('payments')
    },
    {
      label: 'Upcoming Appointments',
      value: metrics.upcomingAppointments,
      sub: `${metrics.openFollowUps} open follow-ups`,
      icon: <CalendarCheck className="w-5 h-5 text-sky-600" />,
      action: () => onNavigate('appointments')
    }
  ];

  return (
    <div className="space-y-6">
      {/* Header */}
      <div className="flex flex-col sm:flex-row sm:items-center justify-between gap-4">
        <div>
          <h1 className="text-2xl font-bold text-slate-900">{business.name} — Operations Desk</h1>
          <p className="text-sm text-slate-500 mt-0.5">
            Real-time metrics computed strictly from isolated tenant records ({business.industry})
          </p>
        </div>
        <div className="flex flex-wrap items-center gap-2">
          <button
            onClick={() => onNavigate('customers')}
            className="inline-flex items-center gap-1.5 px-3.5 py-2 rounded-xl bg-indigo-600 text-white text-sm font-semibold hover:bg-indigo-700 transition shadow-xs"
          >
            <UserPlus className="w-4 h-4" /> Add Customer
          </button>
          <button
            onClick={() => onNavigate('whatsapp')}
            className="inline-flex items-center gap-1.5 px-3.5 py-2 rounded-xl bg-emerald-600 text-white text-sm font-semibold hover:bg-emerald-700 transition shadow-xs"
          >
            <MessageSquare className="w-4 h-4" /> Send WhatsApp Reminder
          </button>
        </div>
      </div>

      {/* KPI Grid */}
      <div className="grid grid-cols-1 sm:grid-cols-2 xl:grid-cols-4 gap-4">
        {kpiCards.map((card, i) => (
          <button
            key={i}
            onClick={card.action}
            className="text-left bg-white p-5 rounded-2xl border border-slate-200 hover:border-indigo-300 transition shadow-2xs group"
          >
            <div className="flex items-center justify-between">
              <span className="text-xs font-semibold uppercase tracking-wider text-slate-500">{card.label}</span>
              <div className="w-9 h-9 rounded-xl bg-slate-50 flex items-center justify-center group-hover:scale-105 transition">
                {card.icon}
              </div>
            </div>
            <div className="text-2xl font-extrabold text-slate-900 mt-3">{card.value}</div>
            <div className="text-xs text-slate-500 mt-1 flex items-center justify-between">
              <span>{card.sub}</span>
              <ArrowUpRight className="w-3.5 h-3.5 text-slate-400 group-hover:text-indigo-600" />
            </div>
          </button>
        ))}
      </div>

      {/* Onboarding Checklist when workspace is brand new */}
      {customers.length === 0 && (
        <div className="bg-indigo-50/70 border border-indigo-200 rounded-2xl p-6">
          <div className="flex items-start gap-3">
            <Sparkles className="w-5 h-5 text-indigo-600 shrink-0 mt-0.5" />
            <div>
              <h3 className="font-bold text-indigo-950 text-base">Your Multi-Tenant Workspace is Live & Empty</h3>
              <p className="text-sm text-indigo-800 mt-1">
                Zero hardcoded customer records exist in your workspace. Follow these steps to populate real business data:
              </p>
              <div className="mt-4 flex flex-wrap gap-2.5">
                <button
                  onClick={() => onNavigate('customers')}
                  className="px-3.5 py-2 rounded-xl bg-indigo-600 text-white text-xs font-semibold hover:bg-indigo-700"
                >
                  1. Add First Customer
                </button>
                <button
                  onClick={() => onNavigate('memberships')}
                  className="px-3.5 py-2 rounded-xl bg-white text-indigo-700 border border-indigo-200 text-xs font-semibold hover:bg-indigo-50"
                >
                  2. Create Membership Plan
                </button>
                <button
                  onClick={() => onNavigate('appointments')}
                  className="px-3.5 py-2 rounded-xl bg-white text-indigo-700 border border-indigo-200 text-xs font-semibold hover:bg-indigo-50"
                >
                  3. Schedule Appointment
                </button>
              </div>
            </div>
          </div>
        </div>
      )}

      {/* Recent Activity Columns */}
      <div className="grid grid-cols-1 lg:grid-cols-2 gap-6">
        {/* Upcoming Appointments */}
        <div className="bg-white rounded-2xl border border-slate-200 p-5">
          <div className="flex items-center justify-between mb-4">
            <h2 className="font-bold text-slate-900 text-base">Upcoming Appointments</h2>
            <button onClick={() => onNavigate('appointments')} className="text-xs font-semibold text-indigo-600">
              View All →
            </button>
          </div>
          {appointments.length === 0 ? (
            <p className="text-sm text-slate-500 py-6 text-center">No appointments scheduled yet.</p>
          ) : (
            <div className="divide-y divide-slate-100">
              {appointments.slice(0, 4).map((apt) => {
                const cust = customers.find((c) => c.id === apt.customer_id);
                return (
                  <div key={apt.id} className="py-3 flex items-center justify-between">
                    <div>
                      <div className="font-semibold text-sm text-slate-900">{apt.title}</div>
                      <div className="text-xs text-slate-500">
                        {cust?.full_name || 'Customer'} • {new Date(apt.scheduled_at).toLocaleString()}
                      </div>
                    </div>
                    <Badge variant={apt.status === 'completed' ? 'success' : 'indigo'}>{apt.status}</Badge>
                  </div>
                );
              })}
            </div>
          )}
        </div>

        {/* Recent Payments */}
        <div className="bg-white rounded-2xl border border-slate-200 p-5">
          <div className="flex items-center justify-between mb-4">
            <h2 className="font-bold text-slate-900 text-base">Recent Ledger Entries</h2>
            <button onClick={() => onNavigate('payments')} className="text-xs font-semibold text-indigo-600">
              Open Ledger →
            </button>
          </div>
          {payments.length === 0 ? (
            <p className="text-sm text-slate-500 py-6 text-center">No payments recorded yet.</p>
          ) : (
            <div className="divide-y divide-slate-100">
              {payments.slice(0, 4).map((pay) => {
                const cust = customers.find((c) => c.id === pay.customer_id);
                return (
                  <div key={pay.id} className="py-3 flex items-center justify-between">
                    <div>
                      <div className="font-semibold text-sm text-slate-900">
                        {cust?.full_name || 'Customer'} — {formatCurrency(pay.amount, business.currency)}
                      </div>
                      <div className="text-xs text-slate-500">
                        {pay.method.toUpperCase()} • {pay.reference_id || 'Direct'}
                      </div>
                    </div>
                    <Badge variant={pay.status === 'paid' ? 'success' : 'warning'}>{pay.status}</Badge>
                  </div>
                );
              })}
            </div>
          )}
        </div>
      </div>
    </div>
  );
}

// ============================================================================
// PHASE 2B: CUSTOMERS CRM VIEW (FULL CRUD + SEARCH + WHATSAPP OPT-IN)
// ============================================================================

function CustomersView({
  business,
  customers,
  onAddCustomer,
  onUpdateCustomer,
  onDeleteCustomer,
  onQuickWhatsApp
}: {
  business: BusinessWorkspace;
  customers: Customer[];
  onAddCustomer: (c: Omit<Customer, 'id' | 'business_id' | 'total_spent' | 'last_visit_at' | 'created_at'>) => Promise<void>;
  onUpdateCustomer: (id: string, updates: Partial<Customer>) => Promise<void>;
  onDeleteCustomer: (id: string) => Promise<void>;
  onQuickWhatsApp: () => void;
}) {
  const [search, setSearch] = useState('');
  const [statusFilter, setStatusFilter] = useState<'all' | 'active' | 'lead' | 'inactive'>('all');
  const [modalOpen, setModalOpen] = useState(false);
  const [editingCustomer, setEditingCustomer] = useState<Customer | null>(null);

  const filtered = useMemo(() => {
    return customers.filter((c) => {
      const matchesQuery =
        c.full_name.toLowerCase().includes(search.toLowerCase()) ||
        c.phone.includes(search) ||
        c.email.toLowerCase().includes(search.toLowerCase());
      const matchesStatus = statusFilter === 'all' || c.status === statusFilter;
      return matchesQuery && matchesStatus;
    });
  }, [customers, search, statusFilter]);

  const handleSave = async (e: React.FormEvent<HTMLFormElement>) => {
    e.preventDefault();
    const fd = new FormData(e.currentTarget);
    const payload = {
      full_name: String(fd.get('full_name') || '').trim(),
      email: String(fd.get('email') || '').trim(),
      phone: String(fd.get('phone') || '').trim(),
      whatsapp_opt_in: fd.get('whatsapp_opt_in') === 'on',
      status: String(fd.get('status') || 'active') as 'active' | 'inactive' | 'lead',
      tags: String(fd.get('tags') || '')
        .split(',')
        .map((t) => t.trim())
        .filter(Boolean),
      notes: String(fd.get('notes') || '').trim()
    };

    if (!payload.full_name || !payload.phone) return;

    if (editingCustomer) {
      await onUpdateCustomer(editingCustomer.id, payload);
    } else {
      await onAddCustomer(payload);
    }
    setModalOpen(false);
    setEditingCustomer(null);
  };

  return (
    <div className="space-y-6">
      <div className="flex flex-col sm:flex-row sm:items-center justify-between gap-4">
        <div>
          <h1 className="text-2xl font-bold text-slate-900">Customer Directory</h1>
          <p className="text-sm text-slate-500">Isolated CRM records for {business.name}</p>
        </div>
        <button
          onClick={() => {
            setEditingCustomer(null);
            setModalOpen(true);
          }}
          className="inline-flex items-center gap-2 px-4 py-2.5 rounded-xl bg-indigo-600 text-white text-sm font-semibold hover:bg-indigo-700 transition shadow-xs"
        >
          <Plus className="w-4 h-4" /> Add Customer
        </button>
      </div>

      {/* Filters */}
      <div className="flex flex-col sm:flex-row gap-3">
        <div className="relative flex-1">
          <Search className="w-4 h-4 text-slate-400 absolute left-3.5 top-3" />
          <input
            type="text"
            value={search}
            onChange={(e) => setSearch(e.target.value)}
            placeholder="Search by customer name, phone, or email..."
            className="w-full pl-10 pr-4 py-2.5 rounded-xl bg-white border border-slate-200 text-sm focus:ring-2 focus:ring-indigo-500 outline-none"
          />
        </div>
        <select
          value={statusFilter}
          onChange={(e) => setStatusFilter(e.target.value as any)}
          className="px-3.5 py-2.5 rounded-xl bg-white border border-slate-200 text-sm font-medium text-slate-700"
        >
          <option value="all">All Statuses ({customers.length})</option>
          <option value="active">Active</option>
          <option value="lead">Lead</option>
          <option value="inactive">Inactive</option>
        </select>
      </div>

      {/* Table or Empty State */}
      {filtered.length === 0 ? (
        <EmptyState
          icon={<Users className="w-6 h-6" />}
          title="No customer records found"
          description="Add your first customer to begin tracking memberships, payments, appointments, and WhatsApp reminders."
          actionLabel="Add Customer"
          onAction={() => {
            setEditingCustomer(null);
            setModalOpen(true);
          }}
        />
      ) : (
        <div className="bg-white rounded-2xl border border-slate-200 overflow-hidden shadow-2xs">
          <div className="overflow-x-auto">
            <table className="w-full text-left border-collapse">
              <thead>
                <tr className="bg-slate-50 border-b border-slate-200 text-[11px] font-bold uppercase tracking-wider text-slate-500">
                  <th className="py-3.5 px-4">Customer</th>
                  <th className="py-3.5 px-4">Contact & WhatsApp</th>
                  <th className="py-3.5 px-4">Status</th>
                  <th className="py-3.5 px-4">Lifetime Spend</th>
                  <th className="py-3.5 px-4 text-right">Actions</th>
                </tr>
              </thead>
              <tbody className="divide-y divide-slate-100 text-sm">
                {filtered.map((cust) => (
                  <tr key={cust.id} className="hover:bg-slate-50/70 transition">
                    <td className="py-3.5 px-4">
                      <div className="font-semibold text-slate-900">{cust.full_name}</div>
                      {cust.tags.length > 0 && (
                        <div className="flex flex-wrap gap-1 mt-1">
                          {cust.tags.map((tag, i) => (
                            <span key={i} className="text-[10px] px-2 py-0.5 rounded bg-slate-100 text-slate-600">
                              {tag}
                            </span>
                          ))}
                        </div>
                      )}
                    </td>
                    <td className="py-3.5 px-4">
                      <div className="text-slate-800 font-medium">{cust.phone}</div>
                      <div className="text-xs text-slate-500">{cust.email || '—'}</div>
                    </td>
                    <td className="py-3.5 px-4">
                      <Badge
                        variant={
                          cust.status === 'active' ? 'success' : cust.status === 'lead' ? 'indigo' : 'neutral'
                        }
                      >
                        {cust.status}
                      </Badge>
                    </td>
                    <td className="py-3.5 px-4 font-semibold text-slate-900">
                      {formatCurrency(cust.total_spent, business.currency)}
                    </td>
                    <td className="py-3.5 px-4 text-right">
                      <div className="inline-flex items-center gap-1">
                        <button
                          onClick={onQuickWhatsApp}
                          title="Send WhatsApp Reminder"
                          className="p-2 rounded-lg text-emerald-600 hover:bg-emerald-50 transition"
                        >
                          <MessageSquare className="w-4 h-4" />
                        </button>
                        <button
                          onClick={() => {
                            setEditingCustomer(cust);
                            setModalOpen(true);
                          }}
                          title="Edit Customer"
                          className="p-2 rounded-lg text-slate-500 hover:bg-slate-100 transition"
                        >
                          <Edit3 className="w-4 h-4" />
                        </button>
                        <button
                          onClick={() => onDeleteCustomer(cust.id)}
                          title="Delete Customer"
                          className="p-2 rounded-lg text-rose-500 hover:bg-rose-50 transition"
                        >
                          <Trash2 className="w-4 h-4" />
                        </button>
                      </div>
                    </td>
                  </tr>
                ))}
              </tbody>
            </table>
          </div>
        </div>
      )}

      {/* Add / Edit Customer Modal */}
      <Modal
        open={modalOpen}
        onClose={() => {
          setModalOpen(false);
          setEditingCustomer(null);
        }}
        title={editingCustomer ? 'Edit Customer Record' : 'Add New Customer'}
        subtitle={`Scoped strictly to business_id: ${business.id}`}
      >
        <form onSubmit={handleSave} className="space-y-4">
          <div>
            <label className="block text-xs font-semibold text-slate-700 uppercase mb-1">Full Name *</label>
            <input
              name="full_name"
              required
              defaultValue={editingCustomer?.full_name || ''}
              placeholder="Priya Nair"
              className="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm"
            />
          </div>
          <div className="grid grid-cols-1 sm:grid-cols-2 gap-3">
            <div>
              <label className="block text-xs font-semibold text-slate-700 uppercase mb-1">Phone (WhatsApp) *</label>
              <input
                name="phone"
                required
                defaultValue={editingCustomer?.phone || ''}
                placeholder="+91 98200 12345"
                className="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm"
              />
            </div>
            <div>
              <label className="block text-xs font-semibold text-slate-700 uppercase mb-1">Email</label>
              <input
                name="email"
                type="email"
                defaultValue={editingCustomer?.email || ''}
                placeholder="priya@example.com"
                className="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm"
              />
            </div>
          </div>
          <div className="grid grid-cols-1 sm:grid-cols-2 gap-3">
            <div>
              <label className="block text-xs font-semibold text-slate-700 uppercase mb-1">Status</label>
              <select
                name="status"
                defaultValue={editingCustomer?.status || 'active'}
                className="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm bg-white"
              >
                <option value="active">Active</option>
                <option value="lead">Lead</option>
                <option value="inactive">Inactive</option>
              </select>
            </div>
            <div>
              <label className="block text-xs font-semibold text-slate-700 uppercase mb-1">Tags (comma separated)</label>
              <input
                name="tags"
                defaultValue={editingCustomer?.tags.join(', ') || ''}
                placeholder="VIP, Morning Batch"
                className="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm"
              />
            </div>
          </div>
          <div>
            <label className="block text-xs font-semibold text-slate-700 uppercase mb-1">Notes</label>
            <textarea
              name="notes"
              rows={2}
              defaultValue={editingCustomer?.notes || ''}
              placeholder="Preferences, medical notes, goals..."
              className="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm"
            />
          </div>
          <label className="flex items-center gap-2 text-sm text-slate-700 cursor-pointer">
            <input
              type="checkbox"
              name="whatsapp_opt_in"
              defaultChecked={editingCustomer ? editingCustomer.whatsapp_opt_in : true}
              className="rounded text-indigo-600"
            />
            Customer opted in to receive WhatsApp reminders
          </label>
          <button
            type="submit"
            className="w-full py-2.5 px-4 rounded-xl bg-indigo-600 text-white font-semibold text-sm hover:bg-indigo-700 transition"
          >
            {editingCustomer ? 'Save Changes' : 'Create Customer'}
          </button>
        </form>
      </Modal>
    </div>
  );
}

// ============================================================================
// PHASE 3A: MEMBERSHIPS & PLANS VIEW
// ============================================================================

function MembershipsView({
  business,
  customers,
  plans,
  memberships,
  onCreatePlan,
  onAssignMembership
}: {
  business: BusinessWorkspace;
  customers: Customer[];
  plans: MembershipPlan[];
  memberships: CustomerMembership[];
  onCreatePlan: (p: Omit<MembershipPlan, 'id' | 'business_id' | 'is_active' | 'created_at'>) => Promise<void>;
  onAssignMembership: (
    customerId: string,
    planId: string,
    startDate: string,
    autoRenew: boolean,
    recordPaymentNow: boolean
  ) => Promise<void>;
}) {
  const [planModal, setPlanModal] = useState(false);
  const [enrollModal, setEnrollModal] = useState(false);

  return (
    <div className="space-y-6">
      <div className="flex flex-col sm:flex-row sm:items-center justify-between gap-4">
        <div>
          <h1 className="text-2xl font-bold text-slate-900">Memberships & Packages</h1>
          <p className="text-sm text-slate-500">Define recurring plans and manage active customer enrollments</p>
        </div>
        <div className="flex flex-wrap gap-2">
          <button
            onClick={() => setPlanModal(true)}
            className="inline-flex items-center gap-1.5 px-3.5 py-2 rounded-xl bg-white border border-slate-300 text-slate-800 text-sm font-semibold hover:bg-slate-50"
          >
            <Plus className="w-4 h-4" /> Create Plan
          </button>
          <button
            onClick={() => setEnrollModal(true)}
            disabled={plans.length === 0 || customers.length === 0}
            className="inline-flex items-center gap-1.5 px-3.5 py-2 rounded-xl bg-indigo-600 text-white text-sm font-semibold hover:bg-indigo-700 disabled:opacity-40"
          >
            <Crown className="w-4 h-4" /> Enroll Customer
          </button>
        </div>
      </div>

      {/* Membership Plans Catalog */}
      <div>
        <h2 className="text-sm font-bold uppercase tracking-wider text-slate-500 mb-3">Your Membership Plans</h2>
        {plans.length === 0 ? (
          <EmptyState
            icon={<Crown className="w-6 h-6" />}
            title="No membership plans configured"
            description="Create monthly, quarterly, or session-based packages for your customers."
            actionLabel="Create First Plan"
            onAction={() => setPlanModal(true)}
          />
        ) : (
          <div className="grid grid-cols-1 md:grid-cols-3 gap-4">
            {plans.map((plan) => (
              <div key={plan.id} className="bg-white p-5 rounded-2xl border border-slate-200 shadow-2xs">
                <div className="flex items-center justify-between">
                  <h3 className="font-bold text-slate-900">{plan.name}</h3>
                  <Badge variant="indigo">{plan.duration_days} Days</Badge>
                </div>
                <div className="text-2xl font-extrabold text-slate-900 mt-2">
                  {formatCurrency(plan.price, business.currency)}
                </div>
                <p className="text-xs text-slate-500 mt-1.5">{plan.description || 'Standard workspace membership plan'}</p>
              </div>
            ))}
          </div>
        )}
      </div>

      {/* Active Customer Enrollments */}
      <div>
        <h2 className="text-sm font-bold uppercase tracking-wider text-slate-500 mb-3">Customer Enrollments</h2>
        {memberships.length === 0 ? (
          <div className="bg-white p-8 rounded-2xl border border-slate-200 text-center text-sm text-slate-500">
            No customer memberships enrolled yet. {customers.length === 0 ? 'Add customers first, then enroll them.' : ''}
          </div>
        ) : (
          <div className="bg-white rounded-2xl border border-slate-200 overflow-x-auto">
            <table className="w-full text-left border-collapse">
              <thead>
                <tr className="bg-slate-50 border-b border-slate-200 text-[11px] font-bold uppercase text-slate-500">
                  <th className="py-3 px-4">Customer</th>
                  <th className="py-3 px-4">Plan</th>
                  <th className="py-3 px-4">Validity</th>
                  <th className="py-3 px-4">Status</th>
                </tr>
              </thead>
              <tbody className="divide-y divide-slate-100 text-sm">
                {memberships.map((m) => {
                  const cust = customers.find((c) => c.id === m.customer_id);
                  const plan = plans.find((p) => p.id === m.plan_id);
                  return (
                    <tr key={m.id}>
                      <td className="py-3 px-4 font-semibold text-slate-900">{cust?.full_name || 'Customer'}</td>
                      <td className="py-3 px-4">{plan?.name || 'Plan'}</td>
                      <td className="py-3 px-4 text-xs text-slate-600">
                        {m.start_date} → {m.end_date}
                      </td>
                      <td className="py-3 px-4">
                        <Badge variant="success">{m.status}</Badge>
                      </td>
                    </tr>
                  );
                })}
              </tbody>
            </table>
          </div>
        )}
      </div>

      {/* Create Plan Modal */}
      <Modal open={planModal} onClose={() => setPlanModal(false)} title="Create Membership Plan">
        <form
          onSubmit={async (e) => {
            e.preventDefault();
            const fd = new FormData(e.currentTarget);
            await onCreatePlan({
              name: String(fd.get('name') || ''),
              description: String(fd.get('description') || ''),
              price: Number(fd.get('price') || 0),
              duration_days: Number(fd.get('duration_days') || 30)
            });
            setPlanModal(false);
          }}
          className="space-y-4"
        >
          <div>
            <label className="block text-xs font-semibold text-slate-700 uppercase mb-1">Plan Name *</label>
            <input name="name" required placeholder="Quarterly Transformation Pass" className="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm" />
          </div>
          <div className="grid grid-cols-2 gap-3">
            <div>
              <label className="block text-xs font-semibold text-slate-700 uppercase mb-1">Price ({business.currency}) *</label>
              <input name="price" type="number" min={0} required placeholder="4500" className="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm" />
            </div>
            <div>
              <label className="block text-xs font-semibold text-slate-700 uppercase mb-1">Duration (Days) *</label>
              <input name="duration_days" type="number" min={1} defaultValue={30} required className="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm" />
            </div>
          </div>
          <div>
            <label className="block text-xs font-semibold text-slate-700 uppercase mb-1">Description</label>
            <textarea name="description" rows={2} className="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm" />
          </div>
          <button type="submit" className="w-full py-2.5 rounded-xl bg-indigo-600 text-white font-semibold text-sm">
            Save Plan
          </button>
        </form>
      </Modal>

      {/* Enroll Customer Modal */}
      <Modal open={enrollModal} onClose={() => setEnrollModal(false)} title="Assign Customer Membership">
        <form
          onSubmit={async (e) => {
            e.preventDefault();
            const fd = new FormData(e.currentTarget);
            await onAssignMembership(
              String(fd.get('customer_id')),
              String(fd.get('plan_id')),
              String(fd.get('start_date')),
              fd.get('auto_renew') === 'on',
              fd.get('record_payment') === 'on'
            );
            setEnrollModal(false);
          }}
          className="space-y-4"
        >
          <div>
            <label className="block text-xs font-semibold text-slate-700 uppercase mb-1">Customer *</label>
            <select name="customer_id" required className="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm bg-white">
              {customers.map((c) => (
                <option key={c.id} value={c.id}>
                  {c.full_name} ({c.phone})
                </option>
              ))}
            </select>
          </div>
          <div>
            <label className="block text-xs font-semibold text-slate-700 uppercase mb-1">Membership Plan *</label>
            <select name="plan_id" required className="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm bg-white">
              {plans.map((p) => (
                <option key={p.id} value={p.id}>
                  {p.name} — {formatCurrency(p.price, business.currency)} ({p.duration_days}d)
                </option>
              ))}
            </select>
          </div>
          <div>
            <label className="block text-xs font-semibold text-slate-700 uppercase mb-1">Start Date *</label>
            <input
              name="start_date"
              type="date"
              required
              defaultValue={new Date().toISOString().slice(0, 10)}
              className="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm"
            />
          </div>
          <label className="flex items-center gap-2 text-sm text-slate-700">
            <input type="checkbox" name="record_payment" defaultChecked className="rounded text-indigo-600" />
            Also record paid invoice in Payments Ledger immediately
          </label>
          <label className="flex items-center gap-2 text-sm text-slate-700">
            <input type="checkbox" name="auto_renew" className="rounded text-indigo-600" />
            Flag for renewal reminder before expiry
          </label>
          <button type="submit" className="w-full py-2.5 rounded-xl bg-indigo-600 text-white font-semibold text-sm">
            Activate Membership
          </button>
        </form>
      </Modal>
    </div>
  );
}

// ============================================================================
// PHASE 3B: PAYMENTS LEDGER VIEW
// ============================================================================

function PaymentsView({
  business,
  customers,
  payments,
  onRecordPayment,
  onUpdatePaymentStatus
}: {
  business: BusinessWorkspace;
  customers: Customer[];
  payments: PaymentRecord[];
  onRecordPayment: (p: Omit<PaymentRecord, 'id' | 'business_id' | 'paid_at' | 'created_at'>) => Promise<void>;
  onUpdatePaymentStatus: (id: string, status: PaymentStatus) => Promise<void>;
}) {
  const [modalOpen, setModalOpen] = useState(false);

  return (
    <div className="space-y-6">
      <div className="flex flex-col sm:flex-row sm:items-center justify-between gap-4">
        <div>
          <h1 className="text-2xl font-bold text-slate-900">Payments & Invoices Ledger</h1>
          <p className="text-sm text-slate-500">Track collected and pending payments across your business</p>
        </div>
        <button
          onClick={() => setModalOpen(true)}
          disabled={customers.length === 0}
          className="inline-flex items-center gap-2 px-4 py-2.5 rounded-xl bg-indigo-600 text-white text-sm font-semibold hover:bg-indigo-700 disabled:opacity-40"
        >
          <Plus className="w-4 h-4" /> Record Payment
        </button>
      </div>

      {payments.length === 0 ? (
        <EmptyState
          icon={<CreditCard className="w-6 h-6" />}
          title="No payment transactions yet"
          description={
            customers.length === 0
              ? 'Add a customer first before recording payments.'
              : 'Record UPI, card, cash, or bank transfer payments to build your real-time revenue ledger.'
          }
          actionLabel={customers.length > 0 ? 'Record First Payment' : undefined}
          onAction={() => setModalOpen(true)}
        />
      ) : (
        <div className="bg-white rounded-2xl border border-slate-200 overflow-x-auto">
          <table className="w-full text-left border-collapse">
            <thead>
              <tr className="bg-slate-50 border-b border-slate-200 text-[11px] font-bold uppercase text-slate-500">
                <th className="py-3.5 px-4">Reference</th>
                <th className="py-3.5 px-4">Customer</th>
                <th className="py-3.5 px-4">Amount</th>
                <th className="py-3.5 px-4">Method</th>
                <th className="py-3.5 px-4">Status</th>
                <th className="py-3.5 px-4 text-right">Update</th>
              </tr>
            </thead>
            <tbody className="divide-y divide-slate-100 text-sm">
              {payments.map((pay) => {
                const cust = customers.find((c) => c.id === pay.customer_id);
                return (
                  <tr key={pay.id}>
                    <td className="py-3.5 px-4 font-mono text-xs text-slate-600">{pay.reference_id || pay.id}</td>
                    <td className="py-3.5 px-4 font-semibold text-slate-900">{cust?.full_name || 'Customer'}</td>
                    <td className="py-3.5 px-4 font-bold text-slate-900">
                      {formatCurrency(pay.amount, business.currency)}
                    </td>
                    <td className="py-3.5 px-4 uppercase text-xs font-medium text-slate-600">{pay.method}</td>
                    <td className="py-3.5 px-4">
                      <Badge
                        variant={
                          pay.status === 'paid' ? 'success' : pay.status === 'pending' ? 'warning' : 'danger'
                        }
                      >
                        {pay.status}
                      </Badge>
                    </td>
                    <td className="py-3.5 px-4 text-right">
                      {pay.status === 'pending' && (
                        <button
                          onClick={() => onUpdatePaymentStatus(pay.id, 'paid')}
                          className="text-xs font-semibold text-emerald-600 hover:text-emerald-800"
                        >
                          Mark Paid
                        </button>
                      )}
                    </td>
                  </tr>
                );
              })}
            </tbody>
          </table>
        </div>
      )}

      <Modal open={modalOpen} onClose={() => setModalOpen(false)} title="Record Customer Payment">
        <form
          onSubmit={async (e) => {
            e.preventDefault();
            const fd = new FormData(e.currentTarget);
            await onRecordPayment({
              customer_id: String(fd.get('customer_id')),
              amount: Number(fd.get('amount') || 0),
              method: String(fd.get('method') || 'upi') as PaymentMethod,
              status: String(fd.get('status') || 'paid') as PaymentStatus,
              reference_id: String(fd.get('reference_id') || `REC-${Date.now().toString().slice(-6)}`),
              notes: String(fd.get('notes') || '')
            });
            setModalOpen(false);
          }}
          className="space-y-4"
        >
          <div>
            <label className="block text-xs font-semibold text-slate-700 uppercase mb-1">Customer *</label>
            <select name="customer_id" required className="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm bg-white">
              {customers.map((c) => (
                <option key={c.id} value={c.id}>
                  {c.full_name} ({c.phone})
                </option>
              ))}
            </select>
          </div>
          <div className="grid grid-cols-2 gap-3">
            <div>
              <label className="block text-xs font-semibold text-slate-700 uppercase mb-1">Amount ({business.currency}) *</label>
              <input name="amount" type="number" min={1} required placeholder="1500" className="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm" />
            </div>
            <div>
              <label className="block text-xs font-semibold text-slate-700 uppercase mb-1">Payment Method</label>
              <select name="method" className="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm bg-white">
                <option value="upi">UPI</option>
                <option value="card">Card</option>
                <option value="cash">Cash</option>
                <option value="bank_transfer">Bank Transfer</option>
              </select>
            </div>
          </div>
          <div className="grid grid-cols-2 gap-3">
            <div>
              <label className="block text-xs font-semibold text-slate-700 uppercase mb-1">Status</label>
              <select name="status" className="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm bg-white">
                <option value="paid">Paid</option>
                <option value="pending">Pending</option>
              </select>
            </div>
            <div>
              <label className="block text-xs font-semibold text-slate-700 uppercase mb-1">Reference / UTR</label>
              <input name="reference_id" placeholder="UTR123456" className="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm" />
            </div>
          </div>
          <button type="submit" className="w-full py-2.5 rounded-xl bg-indigo-600 text-white font-semibold text-sm">
            Save Payment Entry
          </button>
        </form>
      </Modal>
    </div>
  );
}

// ============================================================================
// PHASE 4A: APPOINTMENTS & FOLLOW-UPS VIEW
// ============================================================================

function AppointmentsAndFollowUpsView({
  customers,
  appointments,
  followUps,
  onCreateAppointment,
  onUpdateAppointmentStatus,
  onCreateFollowUp,
  onToggleFollowUp
}: {
  business: BusinessWorkspace;
  customers: Customer[];
  appointments: Appointment[];
  followUps: FollowUpTask[];
  onCreateAppointment: (a: Omit<Appointment, 'id' | 'business_id' | 'status' | 'created_at'>) => Promise<void>;
  onUpdateAppointmentStatus: (id: string, status: AppointmentStatus) => Promise<void>;
  onCreateFollowUp: (f: Omit<FollowUpTask, 'id' | 'business_id' | 'completed' | 'created_at'>) => Promise<void>;
  onToggleFollowUp: (id: string, completed: boolean) => Promise<void>;
}) {
  const [aptModal, setAptModal] = useState(false);
  const [fuModal, setFuModal] = useState(false);

  return (
    <div className="space-y-6">
      <div className="flex flex-col sm:flex-row sm:items-center justify-between gap-4">
        <div>
          <h1 className="text-2xl font-bold text-slate-900">Appointments & Follow-Up Queue</h1>
          <p className="text-sm text-slate-500">Manage bookings, consultations, and customer follow-up tasks</p>
        </div>
        <div className="flex flex-wrap gap-2">
          <button
            onClick={() => setFuModal(true)}
            disabled={customers.length === 0}
            className="inline-flex items-center gap-1.5 px-3.5 py-2 rounded-xl bg-white border border-slate-300 text-slate-800 text-sm font-semibold hover:bg-slate-50 disabled:opacity-40"
          >
            <Plus className="w-4 h-4" /> Add Follow-Up
          </button>
          <button
            onClick={() => setAptModal(true)}
            disabled={customers.length === 0}
            className="inline-flex items-center gap-1.5 px-3.5 py-2 rounded-xl bg-indigo-600 text-white text-sm font-semibold hover:bg-indigo-700 disabled:opacity-40"
          >
            <Calendar className="w-4 h-4" /> Book Appointment
          </button>
        </div>
      </div>

      <div className="grid grid-cols-1 lg:grid-cols-2 gap-6">
        {/* Appointments List */}
        <div className="bg-white rounded-2xl border border-slate-200 p-5">
          <h2 className="font-bold text-slate-900 mb-4">Scheduled Appointments ({appointments.length})</h2>
          {appointments.length === 0 ? (
            <p className="text-sm text-slate-500 py-8 text-center">No appointments scheduled.</p>
          ) : (
            <div className="space-y-3">
              {appointments.map((apt) => {
                const cust = customers.find((c) => c.id === apt.customer_id);
                return (
                  <div key={apt.id} className="p-3.5 rounded-xl border border-slate-200 flex items-center justify-between gap-3">
                    <div>
                      <div className="font-semibold text-sm text-slate-900">{apt.title}</div>
                      <div className="text-xs text-slate-500 mt-0.5">
                        {cust?.full_name || 'Customer'} • {new Date(apt.scheduled_at).toLocaleString()} ({apt.duration_minutes}m)
                      </div>
                    </div>
                    <div className="flex items-center gap-2">
                      <Badge variant={apt.status === 'completed' ? 'success' : apt.status === 'cancelled' ? 'danger' : 'indigo'}>
                        {apt.status}
                      </Badge>
                      {apt.status === 'scheduled' && (
                        <button
                          onClick={() => onUpdateAppointmentStatus(apt.id, 'completed')}
                          className="text-xs font-semibold text-emerald-600 hover:underline"
                        >
                          Complete
                        </button>
                      )}
                    </div>
                  </div>
                );
              })}
            </div>
          )}
        </div>

        {/* Follow-Ups Queue */}
        <div className="bg-white rounded-2xl border border-slate-200 p-5">
          <h2 className="font-bold text-slate-900 mb-4">Customer Follow-Ups ({followUps.length})</h2>
          {followUps.length === 0 ? (
            <p className="text-sm text-slate-500 py-8 text-center">No follow-up tasks in queue.</p>
          ) : (
            <div className="space-y-3">
              {followUps.map((fu) => {
                const cust = customers.find((c) => c.id === fu.customer_id);
                return (
                  <div key={fu.id} className="p-3.5 rounded-xl border border-slate-200 flex items-center justify-between gap-3">
                    <label className="flex items-start gap-3 cursor-pointer">
                      <input
                        type="checkbox"
                        checked={fu.completed}
                        onChange={(e) => onToggleFollowUp(fu.id, e.target.checked)}
                        className="mt-1 rounded text-indigo-600"
                      />
                      <div>
                        <div className={`font-semibold text-sm ${fu.completed ? 'line-through text-slate-400' : 'text-slate-900'}`}>
                          {fu.reason}
                        </div>
                        <div className="text-xs text-slate-500">
                          {cust?.full_name || 'Customer'} • Due {fu.due_date}
                        </div>
                      </div>
                    </label>
                    <Badge variant={fu.priority === 'high' ? 'danger' : fu.priority === 'medium' ? 'warning' : 'neutral'}>
                      {fu.priority}
                    </Badge>
                  </div>
                );
              })}
            </div>
          )}
        </div>
      </div>

      {/* Book Appointment Modal */}
      <Modal open={aptModal} onClose={() => setAptModal(false)} title="Schedule Appointment">
        <form
          onSubmit={async (e) => {
            e.preventDefault();
            const fd = new FormData(e.currentTarget);
            await onCreateAppointment({
              customer_id: String(fd.get('customer_id')),
              title: String(fd.get('title')),
              scheduled_at: String(fd.get('scheduled_at')),
              duration_minutes: Number(fd.get('duration_minutes') || 30),
              assigned_staff: String(fd.get('assigned_staff') || 'Owner'),
              notes: String(fd.get('notes') || '')
            });
            setAptModal(false);
          }}
          className="space-y-4"
        >
          <div>
            <label className="block text-xs font-semibold text-slate-700 uppercase mb-1">Customer *</label>
            <select name="customer_id" required className="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm bg-white">
              {customers.map((c) => (
                <option key={c.id} value={c.id}>
                  {c.full_name}
                </option>
              ))}
            </select>
          </div>
          <div>
            <label className="block text-xs font-semibold text-slate-700 uppercase mb-1">Session / Service Title *</label>
            <input name="title" required placeholder="Initial Consultation / Assessment" className="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm" />
          </div>
          <div className="grid grid-cols-2 gap-3">
            <div>
              <label className="block text-xs font-semibold text-slate-700 uppercase mb-1">Date & Time *</label>
              <input name="scheduled_at" type="datetime-local" required className="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm" />
            </div>
            <div>
              <label className="block text-xs font-semibold text-slate-700 uppercase mb-1">Duration (mins)</label>
              <input name="duration_minutes" type="number" defaultValue={45} className="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm" />
            </div>
          </div>
          <button type="submit" className="w-full py-2.5 rounded-xl bg-indigo-600 text-white font-semibold text-sm">
            Confirm Appointment
          </button>
        </form>
      </Modal>

      {/* Add Follow-Up Modal */}
      <Modal open={fuModal} onClose={() => setFuModal(false)} title="Create Follow-Up Task">
        <form
          onSubmit={async (e) => {
            e.preventDefault();
            const fd = new FormData(e.currentTarget);
            await onCreateFollowUp({
              customer_id: String(fd.get('customer_id')),
              reason: String(fd.get('reason')),
              due_date: String(fd.get('due_date')),
              priority: String(fd.get('priority') || 'medium') as 'low' | 'medium' | 'high'
            });
            setFuModal(false);
          }}
          className="space-y-4"
        >
          <div>
            <label className="block text-xs font-semibold text-slate-700 uppercase mb-1">Customer *</label>
            <select name="customer_id" required className="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm bg-white">
              {customers.map((c) => (
                <option key={c.id} value={c.id}>
                  {c.full_name}
                </option>
              ))}
            </select>
          </div>
          <div>
            <label className="block text-xs font-semibold text-slate-700 uppercase mb-1">Follow-Up Reason *</label>
            <input name="reason" required placeholder="Check on trial experience & membership upgrade" className="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm" />
          </div>
          <div className="grid grid-cols-2 gap-3">
            <div>
              <label className="block text-xs font-semibold text-slate-700 uppercase mb-1">Due Date *</label>
              <input name="due_date" type="date" required defaultValue={new Date().toISOString().slice(0, 10)} className="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm" />
            </div>
            <div>
              <label className="block text-xs font-semibold text-slate-700 uppercase mb-1">Priority</label>
              <select name="priority" defaultValue="high" className="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm bg-white">
                <option value="high">High</option>
                <option value="medium">Medium</option>
                <option value="low">Low</option>
              </select>
            </div>
          </div>
          <button type="submit" className="w-full py-2.5 rounded-xl bg-indigo-600 text-white font-semibold text-sm">
            Save Follow-Up
          </button>
        </form>
      </Modal>
    </div>
  );
}

// ============================================================================
// PHASE 4B: WHATSAPP REMINDERS & TEMPLATE ENGINE VIEW
// ============================================================================

function WhatsAppRemindersView({
  business,
  customers,
  templates,
  reminders,
  onCreateTemplate,
  onLogReminder
}: {
  business: BusinessWorkspace;
  customers: Customer[];
  templates: WhatsAppTemplate[];
  reminders: ReminderLog[];
  onCreateTemplate: (t: Omit<WhatsAppTemplate, 'id' | 'business_id' | 'created_at'>) => Promise<void>;
  onLogReminder: (
    r: Omit<ReminderLog, 'id' | 'business_id' | 'sent_at' | 'status' | 'created_at'>,
    openWhatsAppLink: boolean
  ) => Promise<void>;
}) {
  const [selectedCustomerId, setSelectedCustomerId] = useState<string>(customers[0]?.id || '');
  const [selectedTemplateId, setSelectedTemplateId] = useState<string>(templates[0]?.id || '');
  const [customDate, setCustomDate] = useState<string>(new Date().toISOString().slice(0, 10));
  const [customAmount, setCustomAmount] = useState<string>('');
  const [tplModal, setTplModal] = useState(false);

  useEffect(() => {
    if (!selectedCustomerId && customers.length > 0) setSelectedCustomerId(customers[0].id);
  }, [customers, selectedCustomerId]);

  useEffect(() => {
    if (!selectedTemplateId && templates.length > 0) setSelectedTemplateId(templates[0].id);
  }, [templates, selectedTemplateId]);

  const activeCustomer = customers.find((c) => c.id === selectedCustomerId);
  const activeTemplate = templates.find((t) => t.id === selectedTemplateId);

  const renderedPreview = useMemo(() => {
    if (!activeTemplate) return '';
    return renderWhatsAppMessage(activeTemplate.body, {
      customer_name: activeCustomer?.full_name || 'Customer',
      business_name: business.name,
      date: customDate,
      plan_name: 'Active Membership',
      amount: customAmount ? formatCurrency(Number(customAmount), business.currency) : ''
    });
  }, [activeTemplate, activeCustomer, business, customDate, customAmount]);

  return (
    <div className="space-y-6">
      <div className="flex flex-col sm:flex-row sm:items-center justify-between gap-4">
        <div>
          <h1 className="text-2xl font-bold text-slate-900">WhatsApp Reminder Engine</h1>
          <p className="text-sm text-slate-500">
            Click-to-WhatsApp personalized messaging + audit history (Cloud API configurable in Settings)
          </p>
        </div>
        <button
          onClick={() => setTplModal(true)}
          className="inline-flex items-center gap-1.5 px-3.5 py-2 rounded-xl bg-white border border-slate-300 text-slate-800 text-sm font-semibold hover:bg-slate-50"
        >
          <Plus className="w-4 h-4" /> New Message Template
        </button>
      </div>

      {/* Composer + Live Preview */}
      <div className="grid grid-cols-1 lg:grid-cols-12 gap-6">
        <div className="lg:col-span-7 bg-white p-6 rounded-2xl border border-slate-200 space-y-4">
          <div className="flex items-center justify-between">
            <h2 className="font-bold text-slate-900">Compose & Dispatch Reminder</h2>
            <Badge variant="success">
              {business.whatsapp_mode === 'cloud_api' ? 'Cloud API Mode' : 'Click-to-WhatsApp Mode'}
            </Badge>
          </div>

          {customers.length === 0 ? (
            <div className="p-4 rounded-xl bg-amber-50 border border-amber-200 text-xs text-amber-900">
              Add at least one customer in the Customers directory to dispatch WhatsApp reminders.
            </div>
          ) : (
            <>
              <div className="grid grid-cols-1 sm:grid-cols-2 gap-4">
                <div>
                  <label className="block text-xs font-semibold text-slate-700 uppercase mb-1">Recipient Customer</label>
                  <select
                    value={selectedCustomerId}
                    onChange={(e) => setSelectedCustomerId(e.target.value)}
                    className="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm bg-white"
                  >
                    {customers.map((c) => (
                      <option key={c.id} value={c.id}>
                        {c.full_name} ({c.phone})
                      </option>
                    ))}
                  </select>
                </div>
                <div>
                  <label className="block text-xs font-semibold text-slate-700 uppercase mb-1">Message Template</label>
                  <select
                    value={selectedTemplateId}
                    onChange={(e) => setSelectedTemplateId(e.target.value)}
                    className="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm bg-white"
                  >
                    {templates.map((t) => (
                      <option key={t.id} value={t.id}>
                        {t.name}
                      </option>
                    ))}
                  </select>
                </div>
              </div>

              <div className="grid grid-cols-1 sm:grid-cols-2 gap-4">
                <div>
                  <label className="block text-xs font-semibold text-slate-700 uppercase mb-1">Reference Date</label>
                  <input
                    type="date"
                    value={customDate}
                    onChange={(e) => setCustomDate(e.target.value)}
                    className="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm"
                  />
                </div>
                <div>
                  <label className="block text-xs font-semibold text-slate-700 uppercase mb-1">
                    Amount Variable (Optional)
                  </label>
                  <input
                    type="number"
                    value={customAmount}
                    onChange={(e) => setCustomAmount(e.target.value)}
                    placeholder="e.g. 2500"
                    className="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm"
                  />
                </div>
              </div>

              <div className="flex flex-wrap gap-3 pt-2">
                <button
                  onClick={() =>
                    activeCustomer &&
                    onLogReminder(
                      {
                        customer_id: activeCustomer.id,
                        template_id: activeTemplate?.id || null,
                        channel: 'whatsapp_click',
                        rendered_message: renderedPreview,
                        scheduled_for: new Date().toISOString()
                      },
                      true
                    )
                  }
                  disabled={!activeCustomer}
                  className="inline-flex items-center gap-2 px-5 py-2.5 rounded-xl bg-emerald-600 text-white text-sm font-semibold hover:bg-emerald-700 transition shadow-xs disabled:opacity-50"
                >
                  <Send className="w-4 h-4" /> Send via Click-to-WhatsApp
                </button>
                <button
                  onClick={() =>
                    activeCustomer &&
                    onLogReminder(
                      {
                        customer_id: activeCustomer.id,
                        template_id: activeTemplate?.id || null,
                        channel: 'whatsapp_click',
                        rendered_message: renderedPreview,
                        scheduled_for: new Date(customDate).toISOString()
                      },
                      false
                    )
                  }
                  disabled={!activeCustomer}
                  className="inline-flex items-center gap-2 px-4 py-2.5 rounded-xl bg-slate-100 text-slate-800 text-sm font-semibold hover:bg-slate-200 transition disabled:opacity-50"
                >
                  <Clock className="w-4 h-4" /> Queue Reminder Record
                </button>
              </div>
            </>
          )}
        </div>

        {/* Live WhatsApp Bubble Preview */}
        <div className="lg:col-span-5 bg-[#efeae2] p-5 rounded-2xl border border-slate-200 flex flex-col justify-between">
          <div>
            <div className="flex items-center gap-2 pb-3 mb-4 border-b border-black/10">
              <div className="w-8 h-8 rounded-full bg-emerald-700 text-white flex items-center justify-center text-xs font-bold">
                WA
              </div>
              <div>
                <div className="text-xs font-bold text-slate-900">{activeCustomer?.full_name || 'Customer Preview'}</div>
                <div className="text-[11px] text-slate-600">{activeCustomer?.phone || '+91 XXXXX XXXXX'}</div>
              </div>
            </div>
            <div className="bg-[#d9fdd3] text-slate-900 p-3.5 rounded-2xl rounded-tr-none shadow-xs text-sm leading-relaxed">
              {renderedPreview || 'Select a template to preview personalized message.'}
              <div className="text-[10px] text-slate-500 text-right mt-1">
                {new Date().toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' })} ✓✓
              </div>
            </div>
          </div>
          <p className="text-[11px] text-slate-600 mt-4">
            Zero frontend secrets: Click-to-WhatsApp launches official <code className="font-mono">wa.me</code> deep links, while server-side Cloud API tokens stay strictly in Supabase Edge Function secrets.
          </p>
        </div>
      </div>

      {/* Reminder History Audit Table */}
      <div className="bg-white rounded-2xl border border-slate-200 overflow-hidden">
        <div className="p-5 border-b border-slate-100">
          <h2 className="font-bold text-slate-900">Reminder History & Tracking ({reminders.length})</h2>
        </div>
        {reminders.length === 0 ? (
          <p className="p-8 text-center text-sm text-slate-500">No WhatsApp reminders dispatched or scheduled yet.</p>
        ) : (
          <div className="overflow-x-auto">
            <table className="w-full text-left border-collapse">
              <thead>
                <tr className="bg-slate-50 border-b border-slate-200 text-[11px] font-bold uppercase text-slate-500">
                  <th className="py-3 px-4">Customer</th>
                  <th className="py-3 px-4">Message Rendered</th>
                  <th className="py-3 px-4">Status</th>
                  <th className="py-3 px-4">Timestamp</th>
                </tr>
              </thead>
              <tbody className="divide-y divide-slate-100 text-sm">
                {reminders.map((rem) => {
                  const cust = customers.find((c) => c.id === rem.customer_id);
                  return (
                    <tr key={rem.id}>
                      <td className="py-3 px-4 font-semibold text-slate-900">{cust?.full_name || 'Customer'}</td>
                      <td className="py-3 px-4 text-xs text-slate-600 max-w-md truncate">{rem.rendered_message}</td>
                      <td className="py-3 px-4">
                        <Badge variant={rem.status === 'sent_via_wa_link' ? 'success' : 'warning'}>{rem.status}</Badge>
                      </td>
                      <td className="py-3 px-4 text-xs text-slate-500">
                        {new Date(rem.sent_at || rem.scheduled_for).toLocaleString()}
                      </td>
                    </tr>
                  );
                })}
              </tbody>
            </table>
          </div>
        )}
      </div>

      {/* New Template Modal */}
      <Modal open={tplModal} onClose={() => setTplModal(false)} title="Create WhatsApp Message Template">
        <form
          onSubmit={async (e) => {
            e.preventDefault();
            const fd = new FormData(e.currentTarget);
            await onCreateTemplate({
              name: String(fd.get('name')),
              category: String(fd.get('category')) as WhatsAppTemplate['category'],
              body: String(fd.get('body'))
            });
            setTplModal(false);
          }}
          className="space-y-4"
        >
          <div>
            <label className="block text-xs font-semibold text-slate-700 uppercase mb-1">Template Name *</label>
            <input name="name" required placeholder="Missed Session Check-In" className="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm" />
          </div>
          <div>
            <label className="block text-xs font-semibold text-slate-700 uppercase mb-1">Category</label>
            <select name="category" className="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm bg-white">
              <option value="appointment_reminder">Appointment Reminder</option>
              <option value="membership_renewal">Membership Renewal</option>
              <option value="payment_receipt">Payment Receipt</option>
              <option value="follow_up">General Follow-Up</option>
            </select>
          </div>
          <div>
            <label className="block text-xs font-semibold text-slate-700 uppercase mb-1">Message Body *</label>
            <textarea
              name="body"
              rows={4}
              required
              defaultValue="Hi {{customer_name}}, we missed seeing you at {{business_name}}! Let us know when you'd like to schedule your next visit."
              className="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm"
            />
            <p className="text-[11px] text-slate-500 mt-1">
              Supported placeholders: <code>{'{{customer_name}}'}</code>, <code>{'{{business_name}}'}</code>,{' '}
              <code>{'{{date}}'}</code>, <code>{'{{amount}}'}</code>
            </p>
          </div>
          <button type="submit" className="w-full py-2.5 rounded-xl bg-indigo-600 text-white font-semibold text-sm">
            Save Template
          </button>
        </form>
      </Modal>
    </div>
  );
}

// ============================================================================
// PHASE 5A: REPORTS & ANALYTICS VIEW (REAL COMPUTED AGGREGATIONS)
// ============================================================================

function ReportsAnalyticsView({
  business,
  customers,
  memberships,
  payments,
  appointments,
  reminders
}: {
  business: BusinessWorkspace;
  customers: Customer[];
  memberships: CustomerMembership[];
  payments: PaymentRecord[];
  appointments: Appointment[];
  reminders: ReminderLog[];
}) {
  const analytics = useMemo(() => {
    const paidPayments = payments.filter((p) => p.status === 'paid');
    const totalCollected = paidPayments.reduce((s, p) => s + p.amount, 0);
    const avgRevenuePerCustomer = customers.length > 0 ? totalCollected / customers.length : 0;
    const completedAppointments = appointments.filter((a) => a.status === 'completed').length;
    const completionRate =
      appointments.length > 0 ? Math.round((completedAppointments / appointments.length) * 100) : 0;

    const byMethod = paidPayments.reduce<Record<string, number>>((acc, p) => {
      acc[p.method] = (acc[p.method] || 0) + p.amount;
      return acc;
    }, {});

    return {
      totalCollected,
      avgRevenuePerCustomer,
      completionRate,
      byMethod,
      activeMemberships: memberships.filter((m) => m.status === 'active').length,
      remindersDispatched: reminders.length
    };
  }, [customers, memberships, payments, appointments, reminders]);

  const exportCsv = () => {
    const headers = ['Customer Name', 'Phone', 'Email', 'Status', 'Lifetime Spend'];
    const rows = customers.map((c) => [c.full_name, c.phone, c.email, c.status, c.total_spent]);
    const csv = [headers.join(','), ...rows.map((r) => r.join(','))].join('\n');
    const blob = new Blob([csv], { type: 'text/csv;charset=utf-8;' });
    const url = URL.createObjectURL(blob);
    const a = document.createElement('a');
    a.href = url;
    a.download = `${business.slug}-customers-report.csv`;
    a.click();
  };

  return (
    <div className="space-y-6">
      <div className="flex flex-col sm:flex-row sm:items-center justify-between gap-4">
        <div>
          <h1 className="text-2xl font-bold text-slate-900">Reports & Business Analytics</h1>
          <p className="text-sm text-slate-500">Live SQL-equivalent aggregations across your isolated workspace</p>
        </div>
        <button
          onClick={exportCsv}
          disabled={customers.length === 0}
          className="inline-flex items-center gap-2 px-4 py-2.5 rounded-xl bg-white border border-slate-300 text-slate-800 text-sm font-semibold hover:bg-slate-50 disabled:opacity-40"
        >
          <Download className="w-4 h-4" /> Export Customer CSV
        </button>
      </div>

      <div className="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4">
        <div className="bg-white p-5 rounded-2xl border border-slate-200">
          <div className="text-xs font-semibold uppercase text-slate-500">Total Collected Revenue</div>
          <div className="text-2xl font-extrabold text-slate-900 mt-2">
            {formatCurrency(analytics.totalCollected, business.currency)}
          </div>
        </div>
        <div className="bg-white p-5 rounded-2xl border border-slate-200">
          <div className="text-xs font-semibold uppercase text-slate-500">ARPU (Avg Spend / Customer)</div>
          <div className="text-2xl font-extrabold text-slate-900 mt-2">
            {formatCurrency(analytics.avgRevenuePerCustomer, business.currency)}
          </div>
        </div>
        <div className="bg-white p-5 rounded-2xl border border-slate-200">
          <div className="text-xs font-semibold uppercase text-slate-500">Appointment Completion</div>
          <div className="text-2xl font-extrabold text-slate-900 mt-2">{analytics.completionRate}%</div>
        </div>
        <div className="bg-white p-5 rounded-2xl border border-slate-200">
          <div className="text-xs font-semibold uppercase text-slate-500">WhatsApp Reminders Logged</div>
          <div className="text-2xl font-extrabold text-slate-900 mt-2">{analytics.remindersDispatched}</div>
        </div>
      </div>

      {/* Revenue Breakdown by Payment Method */}
      <div className="bg-white p-6 rounded-2xl border border-slate-200">
        <h2 className="font-bold text-slate-900 mb-4">Revenue Breakdown by Payment Channel</h2>
        {Object.keys(analytics.byMethod).length === 0 ? (
          <p className="text-sm text-slate-500 py-6 text-center">
            No paid transactions recorded yet. Record payments to view channel distribution.
          </p>
        ) : (
          <div className="space-y-3">
            {Object.entries(analytics.byMethod).map(([method, amount]) => {
              const pct = analytics.totalCollected > 0 ? Math.round((amount / analytics.totalCollected) * 100) : 0;
              return (
                <div key={method}>
                  <div className="flex justify-between text-xs font-semibold uppercase mb-1">
                    <span className="text-slate-700">{method}</span>
                    <span className="text-slate-900">
                      {formatCurrency(amount, business.currency)} ({pct}%)
                    </span>
                  </div>
                  <div className="w-full h-2.5 bg-slate-100 rounded-full overflow-hidden">
                    <div className="h-full bg-indigo-600 rounded-full" style={{ width: `${pct}%` }} />
                  </div>
                </div>
              );
            })}
          </div>
        )}
      </div>
    </div>
  );
}

// ============================================================================
// PHASE 5B: WORKSPACE SETTINGS & WHATSAPP CLOUD API CONFIGURATION
// ============================================================================

function SettingsView({
  business,
  sbConfig,
  onUpdateBusiness,
  onUpdateSupabaseConfig
}: {
  business: BusinessWorkspace;
  sbConfig: SupabaseConnectionConfig;
  onUpdateBusiness: (updates: Partial<BusinessWorkspace>) => Promise<void>;
  onUpdateSupabaseConfig: (cfg: SupabaseConnectionConfig) => void;
}) {
  const [url, setUrl] = useState(sbConfig.url);
  const [anonKey, setAnonKey] = useState(sbConfig.anonKey);

  return (
    <div className="space-y-6 max-w-3xl">
      <div>
        <h1 className="text-2xl font-bold text-slate-900">Workspace & Integration Settings</h1>
        <p className="text-sm text-slate-500">Configure business profile, WhatsApp integration mode, and Supabase backend</p>
      </div>

      {/* Business & WhatsApp Architecture Settings */}
      <form
        onSubmit={async (e) => {
          e.preventDefault();
          const fd = new FormData(e.currentTarget);
          await onUpdateBusiness({
            name: String(fd.get('name')),
            phone: String(fd.get('phone')),
            whatsapp_mode: String(fd.get('whatsapp_mode')) as 'click_to_chat' | 'cloud_api',
            whatsapp_phone_number_id: String(fd.get('whatsapp_phone_number_id') || ''),
            whatsapp_business_account_id: String(fd.get('whatsapp_business_account_id') || '')
          });
        }}
        className="bg-white p-6 rounded-2xl border border-slate-200 space-y-4"
      >
        <h2 className="font-bold text-slate-900">Business Profile & WhatsApp Integration</h2>
        <div className="grid grid-cols-1 sm:grid-cols-2 gap-4">
          <div>
            <label className="block text-xs font-semibold text-slate-700 uppercase mb-1">Business Name</label>
            <input name="name" defaultValue={business.name} className="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm" />
          </div>
          <div>
            <label className="block text-xs font-semibold text-slate-700 uppercase mb-1">Support WhatsApp Number</label>
            <input name="phone" defaultValue={business.phone} className="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm" />
          </div>
        </div>

        <div>
          <label className="block text-xs font-semibold text-slate-700 uppercase mb-1">WhatsApp Delivery Mode</label>
          <select
            name="whatsapp_mode"
            defaultValue={business.whatsapp_mode}
            className="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm bg-white"
          >
            <option value="click_to_chat">Click-to-WhatsApp Deep Links (Immediate / Zero API Cost)</option>
            <option value="cloud_api">Official WhatsApp Business Platform Cloud API (Via Server Edge Function)</option>
          </select>
        </div>

        <div className="grid grid-cols-1 sm:grid-cols-2 gap-4">
          <div>
            <label className="block text-xs font-semibold text-slate-700 uppercase mb-1">
              Meta Phone Number ID (Public Identifier)
            </label>
            <input
              name="whatsapp_phone_number_id"
              defaultValue={business.whatsapp_phone_number_id || ''}
              placeholder="e.g. 104829104829104"
              className="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm font-mono"
            />
          </div>
          <div>
            <label className="block text-xs font-semibold text-slate-700 uppercase mb-1">
              WhatsApp Business Account ID (WABA)
            </label>
            <input
              name="whatsapp_business_account_id"
              defaultValue={business.whatsapp_business_account_id || ''}
              placeholder="e.g. 209481029481029"
              className="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm font-mono"
            />
          </div>
        </div>

        <div className="p-3 rounded-xl bg-slate-50 border border-slate-200 text-xs text-slate-600 flex items-start gap-2">
          <KeyRound className="w-4 h-4 text-indigo-600 shrink-0 mt-0.5" />
          <span>
            <strong>Security Policy:</strong> Permanent Meta System User Access Tokens and Razorpay Webhook Secrets are never stored in browser state—configure them strictly via <code className="font-mono">supabase secrets set WHATSAPP_ACCESS_TOKEN=...</code> on your server.
          </span>
        </div>

        <button type="submit" className="px-5 py-2.5 rounded-xl bg-indigo-600 text-white text-sm font-semibold hover:bg-indigo-700">
          Save Workspace Settings
        </button>
      </form>

      {/* Live Supabase Backend Connection */}
      <div className="bg-white p-6 rounded-2xl border border-slate-200 space-y-4">
        <div className="flex items-center justify-between">
          <h2 className="font-bold text-slate-900">Supabase Database & Auth Connection</h2>
          <Badge variant={sbConfig.url && sbConfig.anonKey ? 'success' : 'neutral'}>
            {sbConfig.url && sbConfig.anonKey ? 'Live Endpoint Configured' : 'Session Isolation Mode'}
          </Badge>
        </div>
        <div className="space-y-3">
          <div>
            <label className="block text-xs font-semibold text-slate-700 uppercase mb-1">Supabase Project URL</label>
            <input
              type="url"
              value={url}
              onChange={(e) => setUrl(e.target.value)}
              placeholder="https://your-project-ref.supabase.co"
              className="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm font-mono"
            />
          </div>
          <div>
            <label className="block text-xs font-semibold text-slate-700 uppercase mb-1">Supabase Anon Public Key</label>
            <input
              type="password"
              value={anonKey}
              onChange={(e) => setAnonKey(e.target.value)}
              placeholder="eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
              className="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm font-mono"
            />
          </div>
          <button
            type="button"
            onClick={() => onUpdateSupabaseConfig({ url, anonKey, connected: Boolean(url && anonKey) })}
            className="px-4 py-2 rounded-xl bg-slate-900 text-white text-xs font-semibold hover:bg-slate-800"
          >
            Save & Sync Supabase Credentials
          </button>
        </div>
      </div>
    </div>
  );
}

// ============================================================================
// PHASE 6A: SAAS SUBSCRIPTION & RAZORPAY-READY ORDER ENGINE
// ============================================================================

function SubscriptionBillingView({
  business,
  orders,
  onInitiateUpgradeOrder
}: {
  business: BusinessWorkspace;
  orders: Array<{
    id: string;
    business_id: string;
    target_tier: SubscriptionTier;
    billing_cycle: 'monthly' | 'yearly';
    amount_inr: number;
    gateway: string;
    status: 'pending_gateway_checkout';
    created_at: string;
  }>;
  onInitiateUpgradeOrder: (tier: SubscriptionTier, cycle: 'monthly' | 'yearly', amountInr: number) => void;
}) {
  const [cycle, setCycle] = useState<'monthly' | 'yearly'>('monthly');

  return (
    <div className="space-y-6">
      <div className="flex flex-col sm:flex-row sm:items-center justify-between gap-4">
        <div>
          <h1 className="text-2xl font-bold text-slate-900">SaaS Subscription & Billing</h1>
          <p className="text-sm text-slate-500">
            Current Tier: <strong className="uppercase text-indigo-600">{business.subscription_tier}</strong> (
            {business.subscription_status})
          </p>
        </div>
        <div className="inline-flex rounded-xl bg-slate-200/70 p-1">
          <button
            onClick={() => setCycle('monthly')}
            className={`px-3.5 py-1.5 rounded-lg text-xs font-semibold transition ${
              cycle === 'monthly' ? 'bg-white text-slate-900 shadow-2xs' : 'text-slate-600'
            }`}
          >
            Monthly Billing
          </button>
          <button
            onClick={() => setCycle('yearly')}
            className={`px-3.5 py-1.5 rounded-lg text-xs font-semibold transition ${
              cycle === 'yearly' ? 'bg-white text-slate-900 shadow-2xs' : 'text-slate-600'
            }`}
          >
            Yearly (2 Months Free)
          </button>
        </div>
      </div>

      {/* Plans Grid */}
      <div className="grid grid-cols-1 md:grid-cols-3 gap-6">
        {SAAS_PLANS.map((plan) => {
          const price = cycle === 'monthly' ? plan.monthly_price_inr : plan.yearly_price_inr;
          const isCurrent = business.subscription_tier === plan.id;
          return (
            <div
              key={plan.id}
              className={`bg-white p-6 rounded-2xl border ${
                isCurrent ? 'border-indigo-600 ring-2 ring-indigo-600/10' : 'border-slate-200'
              } flex flex-col justify-between`}
            >
              <div>
                <div className="flex items-center justify-between">
                  <h3 className="font-bold text-lg text-slate-900">{plan.name}</h3>
                  {isCurrent && <Badge variant="indigo">Current Plan</Badge>}
                </div>
                <div className="mt-4">
                  <span className="text-3xl font-extrabold text-slate-900">₹{price.toLocaleString()}</span>
                  <span className="text-xs text-slate-500"> / {cycle === 'monthly' ? 'mo' : 'yr'}</span>
                </div>
                <ul className="mt-5 space-y-2">
                  {plan.features.map((f, idx) => (
                    <li key={idx} className="flex items-start gap-2 text-xs text-slate-600">
                      <Check className="w-4 h-4 text-emerald-600 shrink-0" />
                      <span>{f}</span>
                    </li>
                  ))}
                </ul>
              </div>
              <button
                disabled={isCurrent}
                onClick={() => onInitiateUpgradeOrder(plan.id, cycle, price)}
                className="mt-6 w-full py-2.5 px-4 rounded-xl bg-indigo-600 text-white text-xs font-semibold hover:bg-indigo-700 disabled:bg-slate-100 disabled:text-slate-400 transition"
              >
                {isCurrent ? 'Active Workspace Tier' : 'Create Razorpay Checkout Order'}
              </button>
            </div>
          );
        })}
      </div>

      {/* Gateway Order Log (Never simulates fake successful payment) */}
      <div className="bg-white rounded-2xl border border-slate-200 p-5">
        <div className="flex items-center justify-between mb-3">
          <h2 className="font-bold text-slate-900 text-base">Subscription Checkout Orders (Razorpay Ready)</h2>
          <Badge variant="warning">Webhook Verification Required</Badge>
        </div>
        <p className="text-xs text-slate-500 mb-4">
          In production, clicking upgrade invokes a secure Supabase Edge Function with <code className="font-mono">RAZORPAY_KEY_SECRET</code> to create a signed order ID, and activates the tier only after verifying the Razorpay webhook signature.
        </p>
        {orders.length === 0 ? (
          <p className="text-sm text-slate-500 py-4 text-center">No subscription upgrade orders initiated yet.</p>
        ) : (
          <div className="overflow-x-auto">
            <table className="w-full text-left border-collapse text-sm">
              <thead>
                <tr className="bg-slate-50 border-b border-slate-200 text-[11px] font-bold uppercase text-slate-500">
                  <th className="py-2.5 px-3">Order ID</th>
                  <th className="py-2.5 px-3">Target Plan</th>
                  <th className="py-2.5 px-3">Amount</th>
                  <th className="py-2.5 px-3">Gateway Status</th>
                </tr>
              </thead>
              <tbody className="divide-y divide-slate-100">
                {orders.map((ord) => (
                  <tr key={ord.id}>
                    <td className="py-2.5 px-3 font-mono text-xs">{ord.id}</td>
                    <td className="py-2.5 px-3 uppercase font-semibold text-xs">
                      {ord.target_tier} ({ord.billing_cycle})
                    </td>
                    <td className="py-2.5 px-3 font-bold">₹{ord.amount_inr.toLocaleString()}</td>
                    <td className="py-2.5 px-3">
                      <Badge variant="warning">{ord.status}</Badge>
                    </td>
                  </tr>
                ))}
              </tbody>
            </table>
          </div>
        )}
      </div>
    </div>
  );
}

// ============================================================================
// PHASE 6B: PLATFORM SUPER ADMIN DASHBOARD (MULTI-TENANT GOVERNANCE)
// ============================================================================

function SuperAdminView({
  businesses,
  totalCustomersCount,
  totalPaymentsVolume,
  onSwitchWorkspace
}: {
  businesses: BusinessWorkspace[];
  totalCustomersCount: number;
  totalPaymentsVolume: number;
  onSwitchWorkspace: (bizId: string) => void;
}) {
  return (
    <div className="space-y-6">
      <div>
        <div className="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-full bg-indigo-50 text-indigo-700 text-xs font-bold mb-2">
          <ShieldCheck className="w-3.5 h-3.5" /> SaaS Platform Administrator
        </div>
        <h1 className="text-2xl font-bold text-slate-900">Multi-Tenant Platform Governance</h1>
        <p className="text-sm text-slate-500">Monitor registered tenant workspaces, subscription tiers, and isolation boundaries</p>
      </div>

      <div className="grid grid-cols-1 sm:grid-cols-3 gap-4">
        <div className="bg-white p-5 rounded-2xl border border-slate-200">
          <div className="text-xs font-semibold uppercase text-slate-500">Registered Businesses</div>
          <div className="text-2xl font-extrabold text-slate-900 mt-2">{businesses.length}</div>
        </div>
        <div className="bg-white p-5 rounded-2xl border border-slate-200">
          <div className="text-xs font-semibold uppercase text-slate-500">Total Platform Customers</div>
          <div className="text-2xl font-extrabold text-slate-900 mt-2">{totalCustomersCount}</div>
        </div>
        <div className="bg-white p-5 rounded-2xl border border-slate-200">
          <div className="text-xs font-semibold uppercase text-slate-500">Gross Merchant Volume</div>
          <div className="text-2xl font-extrabold text-slate-900 mt-2">₹{totalPaymentsVolume.toLocaleString()}</div>
        </div>
      </div>

      <div className="bg-white rounded-2xl border border-slate-200 overflow-x-auto">
        <table className="w-full text-left border-collapse text-sm">
          <thead>
            <tr className="bg-slate-50 border-b border-slate-200 text-[11px] font-bold uppercase text-slate-500">
              <th className="py-3.5 px-4">Business Name</th>
              <th className="py-3.5 px-4">Tenant ID</th>
              <th className="py-3.5 px-4">Industry</th>
              <th className="py-3.5 px-4">SaaS Tier</th>
              <th className="py-3.5 px-4 text-right">Context</th>
            </tr>
          </thead>
          <tbody className="divide-y divide-slate-100">
            {businesses.map((biz) => (
              <tr key={biz.id}>
                <td className="py-3.5 px-4 font-semibold text-slate-900">{biz.name}</td>
                <td className="py-3.5 px-4 font-mono text-xs text-slate-500">{biz.id}</td>
                <td className="py-3.5 px-4 text-xs text-slate-600">{biz.industry}</td>
                <td className="py-3.5 px-4">
                  <Badge variant="indigo">{biz.subscription_tier}</Badge>
                </td>
                <td className="py-3.5 px-4 text-right">
                  <button
                    onClick={() => onSwitchWorkspace(biz.id)}
                    className="text-xs font-semibold text-indigo-600 hover:underline"
                  >
                    Inspect Workspace →
                  </button>
                </td>
              </tr>
            ))}
          </tbody>
        </table>
      </div>
    </div>
  );
}

export default
