import React, { useState, useMemo, useRef, useEffect } from "react";
import {
  LayoutGrid, Calendar as CalendarIcon, ListTodo, Wallet, Sparkles,
  Plus, X, TrendingUp, TrendingDown, Flame, Target, Clock,
  CheckCircle2, Circle, Pin, ChevronRight, ChevronLeft, Sun,
  PiggyBank, Zap, BookOpen, Dumbbell, Coffee, ArrowUpRight, ArrowDownRight,
  MapPin, Bell, MoreHorizontal, LayoutList, Kanban, AlarmClock,
  Landmark, CreditCard, Banknote, ShoppingBag, Utensils, Home, GraduationCap,
  Send, Sparkle, RefreshCcw
} from "lucide-react";
import {
  AreaChart, Area, ResponsiveContainer, PieChart, Pie, Cell,
  BarChart, Bar, XAxis, Tooltip
} from "recharts";

/* ---------------------------------------------------------
   FlowTime — Time & Money Organizer
   Design tokens:
   - Sky #6EC6FF -> Mint #8EE4AF gradient = signature duo
   - Emerald #10B981 income, Coral #FF8A65 expense, Gold #F5C451 streaks
   - Display: Space Grotesk (numbers) / Body: system sans
   - Motion: calm on nav transitions only, static elsewhere
--------------------------------------------------------- */

const sparkData = [
  { v: 30 }, { v: 45 }, { v: 38 }, { v: 55 }, { v: 48 }, { v: 62 }, { v: 58 }, { v: 74 },
];

const budgetSlices = [
  { name: "Spent", value: 68, color: "#6EC6FF" },
  { name: "Left", value: 32, color: "#EEF2F5" },
];

const NAV_ITEMS = [
  { id: "dashboard", label: "Dashboard", icon: LayoutGrid },
  { id: "calendar", label: "Calendar", icon: CalendarIcon },
  { id: "planner", label: "Planner", icon: ListTodo },
  { id: "finance", label: "Finance", icon: Wallet },
  { id: "ai", label: "AI", icon: Sparkles },
];

const QUICK_ADD = [
  { label: "Task", icon: ListTodo, color: "#6EC6FF" },
  { label: "Event", icon: CalendarIcon, color: "#8EE4AF" },
  { label: "Expense", icon: ArrowDownRight, color: "#FF8A65" },
  { label: "Income", icon: ArrowUpRight, color: "#10B981" },
  { label: "Habit", icon: Flame, color: "#F5C451" },
  { label: "Goal", icon: Target, color: "#9B87F5" },
  { label: "Note", icon: Pin, color: "#6EC6FF" },
  { label: "Reminder", icon: Clock, color: "#8EE4AF" },
];

/* ---------------- shared bits ---------------- */

function GlassCard({ children, className = "", style = {} }) {
  return (
    <div
      className={`rounded-3xl border border-white/60 shadow-[0_8px_30px_rgb(110,198,255,0.12)] backdrop-blur-xl bg-white/70 ${className}`}
      style={style}
    >
      {children}
    </div>
  );
}

function SectionLabel({ children, action, onAction }) {
  return (
    <div className="flex items-center justify-between mb-3 px-1">
      <h3 className="text-[13px] font-semibold tracking-wide text-slate-500 uppercase">{children}</h3>
      {action && (
        <button onClick={onAction} className="text-[13px] font-medium text-sky-500 flex items-center gap-0.5 hover:text-sky-600">
          {action} <ChevronRight size={14} />
        </button>
      )}
    </div>
  );
}

function CategoryDot({ color }) {
  return <span className="w-1.5 h-1.5 rounded-full inline-block" style={{ background: color }} />;
}

/* ================= DASHBOARD ================= */

function BalanceHero() {
  return (
    <div
      className="relative rounded-[28px] p-6 overflow-hidden shadow-[0_20px_50px_-12px_rgba(110,198,255,0.45)]"
      style={{ background: "linear-gradient(135deg, #6EC6FF 0%, #8EE4AF 100%)" }}
    >
      <div className="absolute inset-0 opacity-20">
        <ResponsiveContainer width="100%" height="100%">
          <AreaChart data={sparkData}>
            <defs>
              <linearGradient id="sparkFill" x1="0" y1="0" x2="0" y2="1">
                <stop offset="0%" stopColor="#fff" stopOpacity={0.6} />
                <stop offset="100%" stopColor="#fff" stopOpacity={0} />
              </linearGradient>
            </defs>
            <Area type="monotone" dataKey="v" stroke="#ffffff" strokeWidth={2} fill="url(#sparkFill)" />
          </AreaChart>
        </ResponsiveContainer>
      </div>
      <div className="relative z-10">
        <p className="text-white/85 text-[13px] font-medium">Current Balance</p>
        <p
          className="text-white text-[38px] font-bold leading-tight mt-1"
          style={{ fontFamily: "'Space Grotesk', sans-serif" }}
        >
          142,350 <span className="text-lg font-semibold text-white/80">DZD</span>
        </p>
        <div className="flex items-center gap-4 mt-4">
          <div className="flex items-center gap-1.5 bg-white/25 rounded-full px-3 py-1.5">
            <ArrowUpRight size={14} className="text-white" />
            <span className="text-white text-[12px] font-semibold">+18,200 income</span>
          </div>
          <div className="flex items-center gap-1.5 bg-white/25 rounded-full px-3 py-1.5">
            <ArrowDownRight size={14} className="text-white" />
            <span className="text-white text-[12px] font-semibold">-9,540 spent</span>
          </div>
        </div>
      </div>
    </div>
  );
}

function ScoreRing({ value, label, color }) {
  const circ = 2 * Math.PI * 26;
  const offset = circ - (value / 100) * circ;
  return (
    <div className="flex flex-col items-center gap-2">
      <div className="relative w-16 h-16">
        <svg width="64" height="64" className="-rotate-90">
          <circle cx="32" cy="32" r="26" stroke="#EEF2F5" strokeWidth="6" fill="none" />
          <circle
            cx="32" cy="32" r="26" stroke={color} strokeWidth="6" fill="none"
            strokeDasharray={circ} strokeDashoffset={offset} strokeLinecap="round"
          />
        </svg>
        <span className="absolute inset-0 flex items-center justify-center text-[13px] font-bold text-slate-700">
          {value}
        </span>
      </div>
      <span className="text-[11px] font-medium text-slate-500 text-center leading-tight">{label}</span>
    </div>
  );
}

function TaskRow({ done, title, time, tag, tagColor }) {
  return (
    <div className="flex items-center gap-3 py-2.5 border-b border-slate-100 last:border-0">
      {done ? (
        <CheckCircle2 size={20} className="text-emerald-400 shrink-0" />
      ) : (
        <Circle size={20} className="text-slate-300 shrink-0" />
      )}
      <div className="flex-1 min-w-0">
        <p className={`text-[14px] font-medium truncate ${done ? "text-slate-400 line-through" : "text-slate-700"}`}>
          {title}
        </p>
        <p className="text-[12px] text-slate-400">{time}</p>
      </div>
      <span
        className="text-[10px] font-semibold px-2 py-1 rounded-full shrink-0"
        style={{ background: `${tagColor}18`, color: tagColor }}
      >
        {tag}
      </span>
    </div>
  );
}

function HabitPill({ icon: Icon, label, streak, done }) {
  return (
    <div className={`flex flex-col items-center gap-1.5 shrink-0 w-16`}>
      <div
        className={`w-12 h-12 rounded-2xl flex items-center justify-center transition-colors ${
          done ? "bg-gradient-to-br from-sky-300 to-emerald-300" : "bg-slate-100"
        }`}
      >
        <Icon size={20} className={done ? "text-white" : "text-slate-400"} />
      </div>
      <span className="text-[11px] font-medium text-slate-600 truncate w-full text-center">{label}</span>
      <span className="text-[10px] text-amber-500 font-semibold flex items-center gap-0.5">
        <Flame size={10} /> {streak}
      </span>
    </div>
  );
}

function Dashboard({ goTo }) {
  return (
    <div className="px-5 pt-6 pb-28 space-y-6">
      <div className="flex items-center justify-between">
        <div>
          <p className="text-[13px] text-slate-400 font-medium">Good morning</p>
          <h1 className="text-[22px] font-bold text-slate-800" style={{ fontFamily: "'Space Grotesk', sans-serif" }}>
            Ahmed 👋
          </h1>
        </div>
        <div className="flex items-center gap-2 bg-white/70 border border-white/60 rounded-full px-3 py-2 shadow-sm backdrop-blur-xl">
          <Sun size={16} className="text-amber-400" />
          <span className="text-[13px] font-semibold text-slate-600">24°C</span>
        </div>
      </div>

      <BalanceHero />

      <GlassCard className="p-4">
        <p className="text-[13px] text-slate-400 italic leading-relaxed">
          "Small, consistent actions compound into extraordinary outcomes."
        </p>
      </GlassCard>

      <div>
        <SectionLabel action="See all" onAction={() => goTo("calendar")}>Today's Schedule</SectionLabel>
        <GlassCard className="p-4">
          <TaskRow done title="Deep work — Compiler project" time="08:00 – 10:00" tag="Focus" tagColor="#6EC6FF" />
          <TaskRow title="ESTIN — Networks lecture" time="10:30 – 12:00" tag="Class" tagColor="#9B87F5" />
          <TaskRow title="Review MEXT scholarship draft" time="14:00 – 15:00" tag="Priority" tagColor="#FF8A65" />
          <TaskRow title="Gym session" time="18:30" tag="Habit" tagColor="#10B981" />
        </GlassCard>
      </div>

      <div>
        <SectionLabel>Productivity & Financial Health</SectionLabel>
        <GlassCard className="p-4 flex justify-around">
          <ScoreRing value={82} label="Productivity" color="#6EC6FF" />
          <ScoreRing value={74} label="Financial Health" color="#8EE4AF" />
          <ScoreRing value={91} label="Habit Consistency" color="#F5C451" />
        </GlassCard>
      </div>

      <div className="grid grid-cols-2 gap-4">
        <GlassCard className="p-4">
          <SectionLabel>Budget</SectionLabel>
          <div className="flex items-center gap-3">
            <div className="w-16 h-16 shrink-0">
              <ResponsiveContainer width="100%" height="100%">
                <PieChart>
                  <Pie data={budgetSlices} dataKey="value" innerRadius={20} outerRadius={30} startAngle={90} endAngle={-270}>
                    {budgetSlices.map((s, i) => <Cell key={i} fill={s.color} />)}
                  </Pie>
                </PieChart>
              </ResponsiveContainer>
            </div>
            <div>
              <p className="text-[18px] font-bold text-slate-700">68%</p>
              <p className="text-[11px] text-slate-400">of monthly limit</p>
            </div>
          </div>
        </GlassCard>

        <GlassCard className="p-4">
          <SectionLabel>Savings Goal</SectionLabel>
          <div className="flex items-center gap-2 mb-2">
            <PiggyBank size={18} className="text-emerald-400" />
            <span className="text-[13px] font-semibold text-slate-700">New Laptop</span>
          </div>
          <div className="w-full h-2 bg-slate-100 rounded-full overflow-hidden">
            <div className="h-full rounded-full bg-gradient-to-r from-sky-300 to-emerald-300" style={{ width: "55%" }} />
          </div>
          <p className="text-[11px] text-slate-400 mt-1.5">82,500 / 150,000 DZD</p>
        </GlassCard>
      </div>

      <div>
        <SectionLabel action="Manage" onAction={() => goTo("planner")}>Daily Habits</SectionLabel>
        <div className="flex gap-3 overflow-x-auto pb-1 -mx-1 px-1">
          <HabitPill icon={Coffee} label="Morning" streak={12} done />
          <HabitPill icon={BookOpen} label="Read" streak={5} done />
          <HabitPill icon={Dumbbell} label="Gym" streak={8} done={false} />
          <HabitPill icon={Zap} label="Study JP" streak={21} done />
        </div>
      </div>

      <div>
        <SectionLabel action="View all" onAction={() => goTo("finance")}>Recent Transactions</SectionLabel>
        <GlassCard className="p-4 space-y-3">
          {[
            { name: "Freelance payment", cat: "Income", amt: "+15,000", up: true },
            { name: "Cheb Coffee", cat: "Food", amt: "-450", up: false },
            { name: "Mobilis recharge", cat: "Bills", amt: "-1,000", up: false },
          ].map((t, i) => (
            <div key={i} className="flex items-center justify-between">
              <div className="flex items-center gap-3">
                <div className={`w-9 h-9 rounded-xl flex items-center justify-center ${t.up ? "bg-emerald-50" : "bg-orange-50"}`}>
                  {t.up ? <TrendingUp size={16} className="text-emerald-500" /> : <TrendingDown size={16} className="text-orange-400" />}
                </div>
                <div>
                  <p className="text-[13px] font-medium text-slate-700">{t.name}</p>
                  <p className="text-[11px] text-slate-400">{t.cat}</p>
                </div>
              </div>
              <span className={`text-[13px] font-bold ${t.up ? "text-emerald-500" : "text-slate-600"}`}>{t.amt} DZD</span>
            </div>
          ))}
        </GlassCard>
      </div>
    </div>
  );
}

/* ================= CALENDAR ================= */

const CAT_COLORS = {
  Focus: "#6EC6FF",
  Class: "#9B87F5",
  Priority: "#FF8A65",
  Habit: "#10B981",
  Personal: "#F5C451",
};

const MONTH_LABEL = "July 2026";
const WEEKDAYS = ["S", "M", "T", "W", "T", "F", "S"];

const MONTH_DAYS = (() => {
  const startOffset = 3;
  const daysInMonth = 31;
  const cells = [];
  for (let i = 0; i < startOffset; i++) cells.push(null);
  for (let d = 1; d <= daysInMonth; d++) cells.push(d);
  return cells;
})();

const EVENTS_BY_DAY = {
  2: [{ title: "Deep work block", cat: "Focus" }],
  3: [{ title: "Gym", cat: "Habit" }, { title: "Scholarship review", cat: "Priority" }],
  6: [{ title: "ESTIN project sync", cat: "Class" }],
  10: [{ title: "MEXT deadline", cat: "Priority" }],
  14: [{ title: "Birthday — Yacine", cat: "Personal" }],
};

const DAY_TIMELINE = [
  { time: "08:00", end: "10:00", title: "Deep work — Compiler project", cat: "Focus", location: "Home" },
  { time: "10:30", end: "12:00", title: "Networks lecture", cat: "Class", location: "ESTIN — Amphi B" },
  { time: "14:00", end: "15:00", title: "Review MEXT scholarship draft", cat: "Priority", location: "" },
  { time: "16:00", end: "16:30", title: "Call — PixelAI co-founder", cat: "Personal", location: "Online" },
  { time: "18:30", end: "19:30", title: "Gym session", cat: "Habit", location: "FitZone" },
];

const WEEK_DAYS = [
  { label: "Mon", date: 29, events: 1 },
  { label: "Tue", date: 30, events: 2 },
  { label: "Wed", date: 1, events: 3, active: true },
  { label: "Thu", date: 2, events: 1 },
  { label: "Fri", date: 3, events: 2 },
  { label: "Sat", date: 4, events: 0 },
  { label: "Sun", date: 5, events: 1 },
];

function CalendarViewSwitch({ view, setView }) {
  const views = ["Day", "Week", "Month"];
  return (
    <div className="flex bg-slate-100 rounded-full p-1">
      {views.map((v) => (
        <button
          key={v}
          onClick={() => setView(v)}
          className={`flex-1 text-[12px] font-semibold py-1.5 rounded-full transition-colors duration-200 ${
            view === v ? "bg-white text-sky-500 shadow-sm" : "text-slate-400"
          }`}
        >
          {v}
        </button>
      ))}
    </div>
  );
}

function MonthGrid({ selectedDay, setSelectedDay }) {
  return (
    <GlassCard className="p-4">
      <div className="grid grid-cols-7 gap-y-1 text-center mb-1">
        {WEEKDAYS.map((w, i) => (
          <span key={i} className="text-[11px] font-semibold text-slate-400">{w}</span>
        ))}
      </div>
      <div className="grid grid-cols-7 gap-y-2">
        {MONTH_DAYS.map((d, i) => {
          const hasEvents = d && EVENTS_BY_DAY[d];
          const isSelected = d === selectedDay;
          const isToday = d === 1;
          return (
            <button
              key={i}
              disabled={!d}
              onClick={() => d && setSelectedDay(d)}
              className="flex flex-col items-center gap-1 py-1"
            >
              <span
                className={`w-8 h-8 flex items-center justify-center rounded-full text-[13px] font-medium transition-colors duration-200 ${
                  isSelected
                    ? "bg-gradient-to-br from-sky-300 to-emerald-300 text-white font-bold"
                    : isToday
                    ? "text-sky-500 font-bold"
                    : d
                    ? "text-slate-600"
                    : "text-transparent"
                }`}
              >
                {d || "-"}
              </span>
              <div className="flex gap-0.5 h-1.5">
                {hasEvents && hasEvents.slice(0, 3).map((e, idx) => (
                  <CategoryDot key={idx} color={CAT_COLORS[e.cat]} />
                ))}
              </div>
            </button>
          );
        })}
      </div>
    </GlassCard>
  );
}

function DayAgenda({ day }) {
  const events = EVENTS_BY_DAY[day];
  if (day !== 1) {
    return (
      <GlassCard className="p-4">
        {events && events.length ? (
          <div className="space-y-2">
            {events.map((e, i) => (
              <div key={i} className="flex items-center gap-2.5 py-1.5">
                <CategoryDot color={CAT_COLORS[e.cat]} />
                <span className="text-[13px] font-medium text-slate-700">{e.title}</span>
              </div>
            ))}
          </div>
        ) : (
          <p className="text-[13px] text-slate-400 text-center py-3">No events on this day</p>
        )}
      </GlassCard>
    );
  }
  return <DayTimeline />;
}

function DayTimeline() {
  return (
    <GlassCard className="p-4">
      <div className="space-y-0">
        {DAY_TIMELINE.map((e, i) => (
          <div key={i} className="flex gap-3 relative">
            <div className="flex flex-col items-center w-12 shrink-0 pt-0.5">
              <span className="text-[11px] font-semibold text-slate-500">{e.time}</span>
              {i < DAY_TIMELINE.length - 1 && <div className="w-px flex-1 bg-slate-100 my-1" style={{ minHeight: 28 }} />}
            </div>
            <div
              className="flex-1 rounded-2xl p-3 mb-3"
              style={{ background: `${CAT_COLORS[e.cat]}12`, borderLeft: `3px solid ${CAT_COLORS[e.cat]}` }}
            >
              <div className="flex items-center justify-between">
                <p className="text-[13px] font-semibold text-slate-700">{e.title}</p>
                <Bell size={13} className="text-slate-300" />
              </div>
              <p className="text-[11px] text-slate-400 mt-0.5">{e.time} – {e.end}</p>
              {e.location && (
                <div className="flex items-center gap-1 mt-1">
                  <MapPin size={11} className="text-slate-300" />
                  <span className="text-[11px] text-slate-400">{e.location}</span>
                </div>
              )}
            </div>
          </div>
        ))}
      </div>
    </GlassCard>
  );
}

function WeekStrip() {
  return (
    <GlassCard className="p-3">
      <div className="grid grid-cols-7 gap-1">
        {WEEK_DAYS.map((d, i) => (
          <div key={i} className="flex flex-col items-center gap-1.5 py-2">
            <span className="text-[10px] font-semibold text-slate-400">{d.label}</span>
            <span
              className={`w-8 h-8 flex items-center justify-center rounded-full text-[12px] font-bold ${
                d.active ? "bg-gradient-to-br from-sky-300 to-emerald-300 text-white" : "text-slate-600"
              }`}
            >
              {d.date}
            </span>
            <div className="flex gap-0.5">
              {Array.from({ length: Math.min(d.events, 3) }).map((_, idx) => (
                <span key={idx} className="w-1 h-1 rounded-full bg-sky-300" />
              ))}
            </div>
          </div>
        ))}
      </div>
    </GlassCard>
  );
}

function Calendar() {
  const [view, setView] = useState("Day");
  const [selectedDay, setSelectedDay] = useState(1);

  return (
    <div className="px-5 pt-6 pb-28 space-y-5">
      <div className="flex items-center justify-between">
        <h1 className="text-[22px] font-bold text-slate-800" style={{ fontFamily: "'Space Grotesk', sans-serif" }}>
          Calendar
        </h1>
        <button className="w-9 h-9 rounded-full bg-white/70 border border-white/60 flex items-center justify-center shadow-sm">
          <MoreHorizo
