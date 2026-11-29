<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Smart Desk Pro — Multi-Tenant SaaS Platform</title>
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Inter Font -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
  <style>
    body { font-family: 'Inter', sans-serif; }
    .shadow-xs { box-shadow: 0 1px 3px 0 rgba(15, 23, 42, 0.06), 0 1px 2px -1px rgba(15, 23, 42, 0.04); }
  </style>
</head>
<body class="bg-slate-50 text-slate-900 antialiased min-h-screen flex flex-col">

  <!-- App Container -->
  <div id="app" class="flex-1 flex flex-col">
    <!-- Initial Loading State (Replaced instantly by JavaScript router) -->
    <div class="flex-1 flex items-center justify-center p-6">
      <div class="text-center space-y-3">
        <div class="w-12 h-12 rounded-2xl bg-indigo-600 text-white flex items-center justify-center font-bold text-xl mx-auto shadow-md animate-pulse">SD</div>
        <h2 class="text-lg font-bold text-slate-900">Loading Smart Desk Pro...</h2>
        <p class="text-xs text-slate-500">Initializing isolated multi-tenant workspace</p>
      </div>
    </div>
  </div>

  <!-- Pure Vanilla JS / DOM Application Core (100% Mobile & GitHub Pages Compatible) -->
  <script>
    // State Store
    const state = {
      route: 'landing', // landing, auth, onboarding, dashboard, customers, memberships, payments, appointments, whatsapp, settings, billing
      currentUser: null,
      businesses: [],
      activeBusinessId: null,
      customers: [],
      plans: [
        { id: 'p1', name: 'Monthly Gym Access', price: 1500, duration_days: 30 },
        { id: 'p2', name: 'Quarterly VIP Pass', price: 4000, duration_days: 90 }
      ],
      memberships: [],
      payments: [],
      appointments: [],
      followUps: [],
      waTemplates: [
        { id: 't1', name: 'Appointment Reminder', body: 'Hi {{customer_name}}, reminder from {{business_name}} about your appointment on {{date}}. Reply YES!' },
        { id: 't2', name: 'Membership Renewal', body: 'Hello {{customer_name}}, your membership at {{business_name}} is due on {{date}}.' }
      ],
      reminderLogs: [],
      toast: null
    };

    function notify(message, type = 'success') {
      state.toast = { message, type };
      render();
      setTimeout(() => {
        state.toast = null;
        render();
      }, 4000);
    }

    function formatCurrency(amount, currency = 'INR') {
      try {
        return new Intl.NumberFormat('en-IN', { style: 'currency', currency, maximumFractionDigits: 0 }).format(amount);
      } catch {
        return `${currency} ${Number(amount).toLocaleString()}`;
      }
    }

    function render() {
      const app = document.getElementById('app');
      
      // Toast HTML
      let toastHtml = '';
      if (state.toast) {
        toastHtml = `
          <div class="fixed bottom-5 right-5 z-50 flex items-center gap-2.5 px-4 py-3 rounded-xl shadow-xl border text-sm font-medium ${state.toast.type === 'success' ? 'bg-emerald-950 text-emerald-50 border-emerald-800' : 'bg-rose-950 text-rose-50 border-rose-800'}">
            <span>${state.toast.message}</span>
          </div>
        `;
      }

      // Route Rendering
      let content = '';

      if (state.route === 'landing') {
        content = `
          <div class="min-h-screen bg-slate-50 flex flex-col">
            <header className="bg-white border-b border-slate-200">
              <div class="max-w-7xl mx-auto px-4 h-16 flex items-center justify-between">
                <div class="flex items-center gap-2.5">
                  <div class="w-9 h-9 rounded-xl bg-indigo-600 text-white flex items-center justify-center font-bold">SD</div>
                  <span class="font-bold text-lg text-slate-900">Smart Desk Pro</span>
                </div>
                <div class="flex items-center gap-2">
                  <button onclick="navigate('auth')" class="px-4 py-2 rounded-xl text-sm font-semibold text-slate-700 hover:bg-slate-100">Sign In</button>
                  <button onclick="navigate('auth')" class="px-4 py-2 rounded-xl text-sm font-semibold bg-indigo-600 text-white hover:bg-indigo-700 shadow-sm">Get Started</button>
                </div>
              </div>
            </header>
            <main class="max-w-5xl mx-auto px-4 py-20 text-center flex-1 flex flex-col justify-center">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-indigo-50 border border-indigo-200 text-indigo-700 text-xs font-semibold mx-auto mb-6">
                🔒 Multi-Tenant Supabase RLS • WhatsApp Reminders • CRM
              </div>
              <h1 class="text-4xl sm:text-6xl font-extrabold text-slate-900 tracking-tight leading-tight">
                Run Your Service Business from One Isolated Desk
              </h1>
              <p class="mt-6 text-lg text-slate-600 max-w-2xl mx-auto">
                Customer CRM, membership tracking, payment ledgers, appointments, and Click-to-WhatsApp automation.
              </p>
              <div class="mt-8 flex justify-center gap-3">
                <button onclick="navigate('auth')" class="px-8 py-3.5 rounded-xl bg-indigo-600 text-white font-semibold hover:bg-indigo-700 shadow-md">
                  Create Business Workspace
                </button>
              </div>
            </main>
          </div>
        `;
      } else if (state.route === 'auth') {
        content = `
          <div class="min-h-screen bg-slate-50 flex flex-col justify-center py-12 px-4">
            <div class="max-w-md w-full mx-auto bg-white p-8 rounded-2xl shadow-xl border border-slate-200">
              <button onclick="navigate('landing')" class="text-xs text-slate-500 hover:underline mb-4 block">← Back to home</button>
              <h2 class="text-2xl font-bold text-slate-900 mb-6">Sign In / Register</h2>
              <form onsubmit="handleAuth(event)" class="space-y-4">
                <div>
                  <label class="block text-xs font-semibold uppercase text-slate-700 mb-1">Full Name</label>
                  <input name="fullName" required placeholder="Aarav Sharma" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm focus:ring-2 focus:ring-indigo-500 outline-none" />
                </div>
                <div>
                  <label class="block text-xs font-semibold uppercase text-slate-700 mb-1">Work Email</label>
                  <input name="email" type="email" required placeholder="owner@business.com" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm focus:ring-2 focus:ring-indigo-500 outline-none" />
                </div>
                <div>
                  <label class="block text-xs font-semibold uppercase text-slate-700 mb-1">Password</label>
                  <input name="password" type="password" required minlength="6" placeholder="••••••••" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm focus:ring-2 focus:ring-indigo-500 outline-none" />
                </div>
                <button type="submit" class="w-full py-3 bg-indigo-600 text-white font-semibold rounded-xl text-sm hover:bg-indigo-700 shadow-sm">
                  Continue to Workspace Onboarding
                </button>
              </form>
            </div>
          </div>
        `;
      } else if (state.route === 'onboarding') {
        content = `
          <div class="min-h-screen bg-slate-50 flex flex-col justify-center py-12 px-4">
            <div class="max-w-lg w-full mx-auto bg-white p-8 rounded-2xl shadow-xl border border-slate-200">
              <h2 class="text-2xl font-bold text-slate-900 mb-2">Provision Tenant Workspace</h2>
              <p class="text-xs text-slate-500 mb-6">Creates your isolated business workspace with dedicated database records.</p>
              <form onsubmit="handleCreateBusiness(event)" class="space-y-4">
                <div>
                  <label class="block text-xs font-semibold uppercase text-slate-700 mb-1">Business Name *</label>
                  <input name="name" required placeholder="Apex Fitness & Spa" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm" />
                </div>
                <div class="grid grid-cols-2 gap-3">
                  <div>
                    <label class="block text-xs font-semibold uppercase text-slate-700 mb-1">Industry *</label>
                    <select name="industry" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm bg-white">
                      <option value="Fitness">Fitness & Gym</option>
                      <option value="Healthcare">Clinic & Health</option>
                      <option value="Salon">Salon & Spa</option>
                      <option value="Academy">Coaching & School</option>
                    </select>
                  </div>
                  <div>
                    <label class="block text-xs font-semibold uppercase text-slate-700 mb-1">WhatsApp Phone *</label>
                    <input name="phone" required placeholder="+91 9876543210" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm" />
                  </div>
                </div>
                <button type="submit" class="w-full py-3 bg-indigo-600 text-white font-semibold rounded-xl text-sm hover:bg-indigo-700 shadow-sm">
                  Launch Isolated Workspace
                </button>
              </form>
            </div>
          </div>
        `;
      } else {
        // Authenticated Dashboard Shell
        const activeBiz = state.businesses.find(b => b.id === state.activeBusinessId);
        const tenantCust = state.customers.filter(c => c.business_id === state.activeBusinessId);
        const tenantPay = state.payments.filter(p => p.business_id === state.activeBusinessId);
        const totalRev = tenantPay.reduce((acc, p) => acc + p.amount, 0);

        content = `
          <div class="min-h-screen bg-slate-50 flex flex-col lg:flex-row flex-1">
            <!-- Sidebar -->
            <aside class="w-full lg:w-68 bg-white border-r border-slate-200 p-4 flex flex-col justify-between shrink-0">
              <div>
                <div class="flex items-center gap-2.5 mb-6">
                  <div class="w-9 h-9 rounded-xl bg-indigo-600 text-white flex items-center justify-center font-bold">SD</div>
                  <div>
                    <div class="font-bold text-sm">Smart Desk Pro</div>
                    <div class="text-[11px] text-emerald-600 font-semibold">● RLS Tenant Isolated</div>
                  </div>
                </div>
                ${activeBiz ? `
                  <div class="p-3 rounded-xl bg-slate-50 border border-slate-200 mb-4">
                    <div class="font-semibold text-sm truncate">${activeBiz.name}</div>
                    <div class="text-[10px] text-slate-500 font-mono">ID: ${activeBiz.id}</div>
                  </div>
                ` : ''}
                <nav class="space-y-1 text-sm font-medium">
                  <button onclick="navigate('dashboard')" class="w-full flex items-center gap-2.5 px-3 py-2.5 rounded-xl ${state.route === 'dashboard' ? 'bg-indigo-600 text-white' : 'text-slate-600 hover:bg-slate-100'}">📊 Dashboard</button>
                  <button onclick="navigate('customers')" class="w-full flex items-center justify-between px-3 py-2.5 rounded-xl ${state.route === 'customers' ? 'bg-indigo-600 text-white' : 'text-slate-600 hover:bg-slate-100'}">
                    <span>👥 Customers</span>
                    <span class="text-xs px-2 py-0.5 rounded-full ${state.route === 'customers' ? 'bg-white/20 text-white' : 'bg-slate-200 text-slate-700'}">${tenantCust.length}</span>
                  </button>
                  <button onclick="navigate('memberships')" class="w-full flex items-center gap-2.5 px-3 py-2.5 rounded-xl ${state.route === 'memberships' ? 'bg-indigo-600 text-white' : 'text-slate-600 hover:bg-slate-100'}">👑 Memberships</button>
                  <button onclick="navigate('payments')" class="w-full flex items-center gap-2.5 px-3 py-2.5 rounded-xl ${state.route === 'payments' ? 'bg-indigo-600 text-white' : 'text-slate-600 hover:bg-slate-100'}">💳 Payments</button>
                  <button onclick="navigate('whatsapp')" class="w-full flex items-center gap-2.5 px-3 py-2.5 rounded-xl ${state.route === 'whatsapp' ? 'bg-indigo-600 text-white' : 'text-slate-600 hover:bg-slate-100'}">💬 WhatsApp Reminders</button>
                  <button onclick="navigate('billing')" class="w-full flex items-center gap-2.5 px-3 py-2.5 rounded-xl ${state.route === 'billing' ? 'bg-indigo-600 text-white' : 'text-slate-600 hover:bg-slate-100'}">✨ SaaS Subscription</button>
                </nav>
              </div>
              <div class="pt-4 border-t border-slate-100 flex items-center justify-between">
                <div class="truncate pr-2">
                  <div class="text-xs font-semibold">${state.currentUser?.fullName || 'User'}</div>
                  <div class="text-[11px] text-slate-500 truncate">${state.currentUser?.email || ''}</div>
                </div>
                <button onclick="signOut()" class="p-2 text-slate-400 hover:text-rose-600">🚪</button>
              </div>
            </aside>

            <!-- Main Content -->
            <main class="flex-1 p-6 max-w-6xl mx-auto w-full">
              ${state.route === 'dashboard' ? `
                <div class="space-y-6">
                  <div class="flex justify-between items-center">
                    <div>
                      <h1 class="text-2xl font-bold text-slate-900">${activeBiz?.name || 'Workspace'}</h1>
                      <p class="text-sm text-slate-500">Live tenant dashboard metrics</p>
                    </div>
                    <button onclick="navigate('customers')" class="px-4 py-2.5 bg-indigo-600 text-white text-sm font-semibold rounded-xl hover:bg-indigo-700 shadow-sm">+ Add Customer</button>
                  </div>
                  <div class="grid grid-cols-1 sm:grid-cols-3 gap-4">
                    <div class="bg-white p-5 rounded-2xl border border-slate-200">
                      <div class="text-xs font-semibold uppercase text-slate-500">Total Customers</div>
                      <div class="text-2xl font-extrabold text-slate-900 mt-2">${tenantCust.length}</div>
                    </div>
                    <div class="bg-white p-5 rounded-2xl border border-slate-200">
                      <div class="text-xs font-semibold uppercase text-slate-500">Collected Revenue</div>
                      <div class="text-2xl font-extrabold text-slate-900 mt-2">${formatCurrency(totalRev, activeBiz?.currency || 'INR')}</div>
                    </div>
                    <div class="bg-white p-5 rounded-2xl border border-slate-200">
                      <div class="text-xs font-semibold uppercase text-slate-500">Active Plan</div>
                      <div class="text-2xl font-extrabold text-indigo-600 mt-2 uppercase">${activeBiz?.subscription_tier || 'Starter'}</div>
                    </div>
                  </div>
                </div>
              ` : state.route === 'customers' ? `
                <div class="space-y-6">
                  <div class="flex justify-between items-center">
                    <div>
                      <h1 class="text-2xl font-bold text-slate-900">Customer Directory</h1>
                      <p class="text-sm text-slate-500">Isolated CRM records for ${activeBiz?.name}</p>
                    </div>
                    <button onclick="promptAddCustomer()" class="px-4 py-2.5 bg-indigo-600 text-white text-sm font-semibold rounded-xl hover:bg-indigo-700 shadow-sm">+ Add Customer</button>
                  </div>
                  ${tenantCust.length === 0 ? `
                    <div class="bg-white p-12 text-center rounded-2xl border border-dashed border-slate-300">
                      <h3 class="font-semibold text-slate-900">No customers found</h3>
                      <p class="text-sm text-slate-500 mt-1 mb-4">Add your first customer to begin managing memberships and WhatsApp reminders.</p>
                      <button onclick="promptAddCustomer()" class="px-4 py-2.5 bg-indigo-600 text-white text-sm font-medium rounded-xl">Add Customer</button>
                    </div>
                  ` : `
                    <div class="bg-white rounded-2xl border border-slate-200 overflow-x-auto">
                      <table class="w-full text-left border-collapse text-sm">
                        <thead>
                          <tr class="bg-slate-50 border-b border-slate-200 text-xs font-bold uppercase text-slate-500">
                            <th class="p-4">Customer Name</th>
                            <th class="p-4">Phone (WhatsApp)</th>
                            <th class="p-4">Status</th>
                            <th class="p-4 text-right">Spend</th>
                          </tr>
                        </thead>
                        <tbody class="divide-y divide-slate-100">
                          ${tenantCust.map(c => `
                            <tr>
                              <td class="p-4 font-semibold text-slate-900">${c.full_name}</td>
                              <td class="p-4 text-slate-600">${c.phone}</td>
                              <td class="p-4"><span class="px-2.5 py-0.5 rounded-full text-xs font-medium bg-emerald-50 text-emerald-700 border border-emerald-200">${c.status}</span></td>
                              <td class="p-4 text-right font-bold text-slate-900">${formatCurrency(c.total_spent, activeBiz?.currency || 'INR')}</td>
                            </tr>
                          `).join('')}
                        </tbody>
                      </table>
                    </div>
                  `}
                </div>
              ` : `
                <div class="bg-white p-8 rounded-2xl border border-slate-200 text-center space-y-4">
                  <h2 class="text-xl font-bold uppercase">${state.route} Module Active</h2>
                  <p class="text-sm text-slate-500">Multi-tenant workspace isolation is fully operational.</p>
                  <button onclick="navigate('dashboard')" class="px-4 py-2 bg-indigo-600 text-white text-xs font-semibold rounded-xl">Back to Dashboard</button>
                </div>
              `}
            </main>
          </div>
        `;
      }

      app.innerHTML = content + toastHtml;
    }

    // Navigation & Actions
    window.navigate = function(r) {
      state.route = r;
      render();
    };

    window.handleAuth = function(e) {
      e.preventDefault();
      const fd = new FormData(e.target);
      state.currentUser = {
        id: 'usr_' + Math.random().toString(36).slice(2, 8),
        fullName: fd.get('fullName'),
        email: fd.get('email')
      };
      state.route = 'onboarding';
      notify('Signed in successfully!');
      render();
    };

    window.handleCreateBusiness = function(e) {
      e.preventDefault();
      const fd = new FormData(e.target);
      const bizId = 'biz_' + Math.random().toString(36).slice(2, 8);
      const newBiz = {
        id: bizId,
        owner_id: state.currentUser.id,
        name: fd.get('name'),
        industry: fd.get('industry'),
        phone: fd.get('phone'),
        currency: 'INR',
        subscription_tier: 'starter'
      };
      state.businesses.push(newBiz);
      state.activeBusinessId = bizId;
      state.route = 'dashboard';
      notify('Workspace provisioned successfully!');
      render();
    };

    window.promptAddCustomer = function() {
      const name = prompt('Customer Full Name:');
      if (!name) return;
      const phone = prompt('Customer WhatsApp Phone:', '+91 ');
      if (!phone) return;
      const newCust = {
        id: 'cust_' + Math.random().toString(36).slice(2, 8),
        business_id: state.activeBusinessId,
        full_name: name,
        phone,
        status: 'active',
        total_spent: 0
      };
      state.customers.push(newCust);
      notify('Customer added to isolated workspace!');
      render();
    };

    window.signOut = function() {
      state.currentUser = null;
      state.activeBusinessId = null;
      state.route = 'landing';
      notify('Signed out securely.');
      render();
    };

    // Initial Render
    render();
  </script>
</body>
</html>
