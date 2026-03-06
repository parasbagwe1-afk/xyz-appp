import { useState, useEffect, useRef, useCallback } from "react";
import { LineChart, Line, BarChart, Bar, XAxis, YAxis, Tooltip, ResponsiveContainer, RadialBarChart, RadialBar, PieChart, Pie, Cell } from "recharts";

// ============================================================
// THEME & CONSTANTS
// ============================================================
const THEME = {
  dark: {
    bg: "#0a0a0f",
    surface: "#111118",
    card: "#16161f",
    border: "#1e1e2e",
    text: "#e8e8f0",
    muted: "#6b6b80",
    accent: "#6c63ff",
    accentSoft: "#6c63ff22",
    green: "#22d3a5",
    orange: "#ff8c42",
    pink: "#ff6b9d",
    blue: "#4db8ff",
    yellow: "#ffd166",
  },
  light: {
    bg: "#f5f5fa",
    surface: "#ffffff",
    card: "#ffffff",
    border: "#e0e0f0",
    text: "#1a1a2e",
    muted: "#9090a8",
    accent: "#6c63ff",
    accentSoft: "#6c63ff15",
    green: "#16a880",
    orange: "#e8720e",
    pink: "#e8426e",
    blue: "#2196f3",
    yellow: "#e6a800",
  },
};

const INDIAN_FOODS = [
  { name: "Roti (1 piece)", cal: 80 },
  { name: "Rice (1 cup cooked)", cal: 200 },
  { name: "Dal (1 cup)", cal: 150 },
  { name: "Paneer curry (100g)", cal: 220 },
  { name: "Samosa (1 pc)", cal: 260 },
  { name: "Idli (2 pcs)", cal: 130 },
  { name: "Dosa (1 plain)", cal: 170 },
  { name: "Poha (1 cup)", cal: 250 },
  { name: "Upma (1 cup)", cal: 230 },
  { name: "Paratha (1 pc)", cal: 200 },
  { name: "Curd (100g)", cal: 60 },
  { name: "Banana (1 medium)", cal: 90 },
  { name: "Apple (1 medium)", cal: 80 },
  { name: "Boiled Egg (1)", cal: 70 },
  { name: "Chicken curry (100g)", cal: 200 },
  { name: "Rajma (1 cup)", cal: 180 },
  { name: "Chole (1 cup)", cal: 200 },
  { name: "Biryani (1 cup)", cal: 350 },
  { name: "Masala chai (1 cup)", cal: 50 },
  { name: "Lassi (1 glass)", cal: 150 },
];

const HABITS = [
  { id: "workout", label: "Workout", icon: "🏋️", color: "#ff8c42" },
  { id: "water", label: "Drink Water", icon: "💧", color: "#4db8ff" },
  { id: "study", label: "Study", icon: "📚", color: "#6c63ff" },
  { id: "sleep", label: "Sleep 8h", icon: "😴", color: "#22d3a5" },
  { id: "meditate", label: "Meditate", icon: "🧘", color: "#ff6b9d" },
  { id: "noJunk", label: "No Junk Food", icon: "🥗", color: "#ffd166" },
];

const FOCUS_PLAYLISTS = [
  { name: "Deep Focus Study", icon: "🎧", query: "deep focus study music 3 hours", color: "#6c63ff" },
  { name: "Lo-fi Beats", icon: "🎵", query: "lofi hip hop beats to study", color: "#ff6b9d" },
  { name: "Meditation & Calm", icon: "🧘", query: "meditation music relaxing", color: "#22d3a5" },
  { name: "Workout Energy", icon: "🔥", query: "workout motivation music mix", color: "#ff8c42" },
];

// ============================================================
// UTILITIES
// ============================================================
const calcBMI = (weight, height) => {
  if (!weight || !height) return null;
  const h = height / 100;
  return (weight / (h * h)).toFixed(1);
};

const getBMICategory = (bmi) => {
  if (!bmi) return "";
  if (bmi < 18.5) return { label: "Underweight", color: "#4db8ff" };
  if (bmi < 25) return { label: "Normal", color: "#22d3a5" };
  if (bmi < 30) return { label: "Overweight", color: "#ffd166" };
  return { label: "Obese", color: "#ff6b9d" };
};

const calcTDEE = (profile) => {
  if (!profile.weight || !profile.height || !profile.age) return 2000;
  const bmr = 10 * profile.weight + 6.25 * profile.height - 5 * profile.age + (profile.gender === "female" ? -161 : 5);
  const activityMap = { sedentary: 1.2, light: 1.375, moderate: 1.55, active: 1.725 };
  return Math.round(bmr * (activityMap[profile.activity] || 1.375));
};

const today = () => new Date().toISOString().split("T")[0];
const formatTime = (s) => `${String(Math.floor(s / 60)).padStart(2, "0")}:${String(s % 60).padStart(2, "0")}`;

// ============================================================
// CONFETTI COMPONENT
// ============================================================
const Confetti = ({ active }) => {
  const colors = ["#6c63ff", "#22d3a5", "#ff8c42", "#ff6b9d", "#ffd166", "#4db8ff"];
  if (!active) return null;
  return (
    <div style={{ position: "fixed", top: 0, left: 0, width: "100%", height: "100%", pointerEvents: "none", zIndex: 9999 }}>
      {Array.from({ length: 60 }).map((_, i) => (
        <div key={i} style={{
          position: "absolute",
          top: "-10px",
          left: `${Math.random() * 100}%`,
          width: `${Math.random() * 10 + 5}px`,
          height: `${Math.random() * 10 + 5}px`,
          backgroundColor: colors[Math.floor(Math.random() * colors.length)],
          borderRadius: Math.random() > 0.5 ? "50%" : "0",
          animation: `confettiFall ${Math.random() * 2 + 1.5}s ease-in forwards`,
          animationDelay: `${Math.random() * 0.5}s`,
        }} />
      ))}
    </div>
  );
};

// ============================================================
// CIRCULAR PROGRESS
// ============================================================
const CircularProgress = ({ value, max, size = 80, color, label, sublabel, thickness = 8 }) => {
  const pct = Math.min((value / max) * 100, 100);
  const r = (size - thickness) / 2;
  const circ = 2 * Math.PI * r;
  const dash = (pct / 100) * circ;
  return (
    <div style={{ display: "flex", flexDirection: "column", alignItems: "center", gap: 4 }}>
      <svg width={size} height={size} style={{ transform: "rotate(-90deg)" }}>
        <circle cx={size / 2} cy={size / 2} r={r} fill="none" stroke="#1e1e2e" strokeWidth={thickness} />
        <circle cx={size / 2} cy={size / 2} r={r} fill="none" stroke={color} strokeWidth={thickness}
          strokeDasharray={`${dash} ${circ - dash}`} strokeLinecap="round"
          style={{ transition: "stroke-dasharray 0.6s ease" }} />
      </svg>
      <div style={{ textAlign: "center", marginTop: -size / 2 - 10, position: "relative", top: -size / 2 + 10, pointerEvents: "none" }}>
        <div style={{ fontSize: 16, fontWeight: 700, color: "#e8e8f0" }}>{label}</div>
        {sublabel && <div style={{ fontSize: 11, color: "#6b6b80" }}>{sublabel}</div>}
      </div>
    </div>
  );
};

// ============================================================
// MAIN APP
// ============================================================
export default function LifeTrackStudent() {
  const [darkMode, setDarkMode] = useState(true);
  const [activeTab, setActiveTab] = useState("dashboard");
  const [confetti, setConfetti] = useState(false);
  const t = darkMode ? THEME.dark : THEME.light;

  // Profile
  const [profile, setProfile] = useState({
    name: "Alex", height: 170, weight: 72, age: 20, gender: "male",
    activity: "moderate", goalWeight: 65, goal: "fat_loss",
    subjects: ["Mathematics", "Physics", "Chemistry", "English", "CS"],
  });

  // Weight log
  const [weightLog, setWeightLog] = useState([
    { date: "2025-02-01", w: 74 }, { date: "2025-02-08", w: 73.5 },
    { date: "2025-02-15", w: 73 }, { date: "2025-02-22", w: 72.5 },
    { date: "2025-03-01", w: 72 },
  ]);
  const [newWeight, setNewWeight] = useState("");

  // Water
  const [waterToday, setWaterToday] = useState(1250);
  const waterGoal = 2500;

  // Calories
  const [meals, setMeals] = useState({ breakfast: [], lunch: [], dinner: [], snacks: [] });
  const [mealSearch, setMealSearch] = useState("");
  const [activeMeal, setActiveMeal] = useState("breakfast");

  // Study Timer
  const [studyTimer, setStudyTimer] = useState(0);
  const [timerRunning, setTimerRunning] = useState(false);
  const [timerMode, setTimerMode] = useState("pomodoro"); // pomodoro | manual
  const [pomodoroPhase, setPomodoroPhase] = useState("work"); // work | break
  const [studyLog, setStudyLog] = useState([
    { date: "Mon", hours: 3.5 }, { date: "Tue", hours: 5 },
    { date: "Wed", hours: 2 }, { date: "Thu", hours: 6 },
    { date: "Fri", hours: 4 }, { date: "Sat", hours: 7 }, { date: "Sun", hours: 1 },
  ]);
  const timerRef = useRef(null);

  // Attendance
  const [attendance, setAttendance] = useState(
    profile.subjects.reduce((acc, s) => ({ ...acc, [s]: { total: 20, present: 16 } }), {})
  );

  // Habits
  const [habitLog, setHabitLog] = useState({});
  const [streaks, setStreaks] = useState({ workout: 5, water: 12, study: 8, sleep: 3, meditate: 1, noJunk: 6 });

  // Diet plan
  const [dietPlan, setDietPlan] = useState(null);

  // ---- Timer Logic ----
  useEffect(() => {
    if (timerRunning) {
      timerRef.current = setInterval(() => {
        setStudyTimer((prev) => {
          if (timerMode === "pomodoro") {
            const limit = pomodoroPhase === "work" ? 25 * 60 : 5 * 60;
            if (prev >= limit - 1) {
              setPomodoroPhase((p) => p === "work" ? "break" : "work");
              return 0;
            }
          }
          return prev + 1;
        });
      }, 1000);
    } else clearInterval(timerRef.current);
    return () => clearInterval(timerRef.current);
  }, [timerRunning, timerMode, pomodoroPhase]);

  const totalCals = Object.values(meals).flat().reduce((s, f) => s + f.cal, 0);
  const calGoal = calcTDEE(profile);
  const bmi = calcBMI(profile.weight, profile.height);
  const bmiCat = getBMICategory(parseFloat(bmi));

  const triggerConfetti = () => { setConfetti(true); setTimeout(() => setConfetti(false), 3000); };

  const addWater = (ml) => {
    const next = Math.min(waterToday + ml, waterGoal);
    setWaterToday(next);
    if (next >= waterGoal) triggerConfetti();
  };

  const addFood = (food) => {
    setMeals((prev) => ({ ...prev, [activeMeal]: [...prev[activeMeal], food] }));
  };

  const logWeight = () => {
    if (!newWeight) return;
    setWeightLog((prev) => [...prev, { date: today(), w: parseFloat(newWeight) }]);
    setProfile((p) => ({ ...p, weight: parseFloat(newWeight) }));
    setNewWeight("");
  };

  const toggleHabit = (id) => {
    const key = today();
    setHabitLog((prev) => {
      const dayLog = prev[key] || {};
      const wasOn = dayLog[id];
      if (!wasOn) {
        setStreaks((s) => ({ ...s, [id]: (s[id] || 0) + 1 }));
      }
      return { ...prev, [key]: { ...dayLog, [id]: !wasOn } };
    });
  };

  const generateDietPlan = () => {
    const plans = {
      fat_loss: {
        Mon: { b: "Oats with banana + black coffee", l: "2 roti + dal + salad", d: "Grilled chicken + veggies", s: "Apple + curd" },
        Tue: { b: "Poha + green tea", l: "Brown rice + rajma + salad", d: "2 roti + paneer sabzi", s: "Boiled egg + nuts" },
        Wed: { b: "Idli (3) + sambar", l: "Roti + chole + raita", d: "Moong dal khichdi", s: "Fruit bowl" },
      },
      muscle_gain: {
        Mon: { b: "6 egg whites + oats", l: "Rice + chicken curry + dal", d: "Roti + paneer + milk", s: "Banana + peanut butter" },
        Tue: { b: "Paratha + curd + boiled eggs", l: "Biryani + raita", d: "Rice + fish curry", s: "Protein shake" },
        Wed: { b: "Upma + milk", l: "Rice + mutton curry", d: "Roti + egg curry", s: "Nuts + dates" },
      },
    };
    setDietPlan(plans[profile.goal] || plans.fat_loss);
  };

  const attendancePct = (s) => {
    const a = attendance[s];
    return a ? Math.round((a.present / a.total) * 100) : 0;
  };

  const bunkable = (s) => {
    const a = attendance[s];
    if (!a) return 0;
    const minPresent = Math.ceil(0.75 * a.total);
    return Math.max(0, a.present - minPresent);
  };

  // ---- CSS Injection ----
  useEffect(() => {
    const style = document.createElement("style");
    style.innerHTML = `
      @import url('https://fonts.googleapis.com/css2?family=Syne:wght@400;500;600;700;800&family=DM+Sans:wght@300;400;500;600&display=swap');
      * { box-sizing: border-box; margin: 0; padding: 0; }
      body { font-family: 'DM Sans', sans-serif; }
      ::-webkit-scrollbar { width: 4px; }
      ::-webkit-scrollbar-track { background: transparent; }
      ::-webkit-scrollbar-thumb { background: #2a2a3e; border-radius: 4px; }
      input, select, textarea { font-family: 'DM Sans', sans-serif; }
      @keyframes confettiFall {
        0% { transform: translateY(0) rotate(0deg); opacity: 1; }
        100% { transform: translateY(100vh) rotate(720deg); opacity: 0; }
      }
      @keyframes slideUp { from { opacity: 0; transform: translateY(20px); } to { opacity: 1; transform: translateY(0); } }
      @keyframes pulse { 0%,100% { opacity: 1; } 50% { opacity: 0.5; } }
      @keyframes ripple { 0% { transform: scale(0.8); opacity: 1; } 100% { transform: scale(2); opacity: 0; } }
      .card-enter { animation: slideUp 0.35s ease forwards; }
      .tab-btn:hover { opacity: 0.85; }
      .food-item:hover { background: #1e1e2e !important; cursor: pointer; }
      .habit-btn:hover { transform: scale(1.05); }
      .action-btn:hover { filter: brightness(1.15); }
    `;
    document.head.appendChild(style);
    return () => document.head.removeChild(style);
  }, []);

  // ============================================================
  // RENDER HELPERS
  // ============================================================
  const Card = ({ children, style = {}, className = "" }) => (
    <div className={`card-enter ${className}`} style={{
      background: t.card, border: `1px solid ${t.border}`, borderRadius: 20,
      padding: "20px", ...style,
    }}>{children}</div>
  );

  const TabBtn = ({ id, icon, label }) => (
    <button className="tab-btn" onClick={() => setActiveTab(id)} style={{
      display: "flex", flexDirection: "column", alignItems: "center", gap: 4,
      padding: "8px 14px", borderRadius: 14, border: "none", cursor: "pointer",
      background: activeTab === id ? t.accentSoft : "transparent",
      color: activeTab === id ? t.accent : t.muted,
      transition: "all 0.2s ease",
    }}>
      <span style={{ fontSize: 20 }}>{icon}</span>
      <span style={{ fontSize: 10, fontWeight: 600, letterSpacing: "0.05em" }}>{label}</span>
    </button>
  );

  const Pill = ({ children, color, onClick }) => (
    <button onClick={onClick} className="action-btn" style={{
      background: color + "22", color, border: `1px solid ${color}44`,
      borderRadius: 100, padding: "6px 14px", fontSize: 13, fontWeight: 600,
      cursor: "pointer", transition: "all 0.2s",
    }}>{children}</button>
  );

  const Input = ({ ...props }) => (
    <input {...props} style={{
      background: t.surface, border: `1px solid ${t.border}`, borderRadius: 12,
      padding: "10px 14px", color: t.text, fontSize: 14, outline: "none",
      width: "100%", ...props.style,
    }} />
  );

  // ============================================================
  // DASHBOARD TAB
  // ============================================================
  const DashboardTab = () => {
    const goals = [
      { label: "Calories", value: totalCals, max: calGoal, color: t.orange, unit: "kcal", icon: "🔥" },
      { label: "Water", value: waterToday, max: waterGoal, color: t.blue, unit: "ml", icon: "💧" },
      { label: "Study", value: 4.5, max: 8, color: t.accent, unit: "hrs", icon: "📚" },
    ];
    return (
      <div style={{ display: "flex", flexDirection: "column", gap: 16 }}>
        {/* Header */}
        <div style={{ display: "flex", justifyContent: "space-between", alignItems: "flex-start" }}>
          <div>
            <div style={{ fontSize: 13, color: t.muted, fontWeight: 500 }}>Good morning 🌅</div>
            <h1 style={{ fontSize: 28, fontWeight: 800, color: t.text, fontFamily: "Syne, sans-serif", lineHeight: 1.1 }}>
              {profile.name}
            </h1>
          </div>
          <div style={{
            width: 46, height: 46, borderRadius: "50%",
            background: `linear-gradient(135deg, ${t.accent}, ${t.pink})`,
            display: "flex", alignItems: "center", justifyContent: "center",
            fontSize: 20, cursor: "pointer",
          }} onClick={() => setActiveTab("profile")}>
            {profile.name[0]}
          </div>
        </div>

        {/* Streak Banner */}
        <Card style={{ background: `linear-gradient(135deg, ${t.accent}22, ${t.pink}22)`, border: `1px solid ${t.accent}44` }}>
          <div style={{ display: "flex", justifyContent: "space-between", alignItems: "center" }}>
            <div>
              <div style={{ fontSize: 12, color: t.muted }}>Current Streak</div>
              <div style={{ fontSize: 32, fontWeight: 800, color: t.accent, fontFamily: "Syne" }}>
                🔥 {Math.max(...Object.values(streaks))} days
              </div>
            </div>
            <div style={{ textAlign: "right" }}>
              <div style={{ fontSize: 12, color: t.muted }}>Best habit</div>
              <div style={{ fontSize: 14, fontWeight: 700, color: t.text }}>Drink Water</div>
              <div style={{ fontSize: 12, color: t.green }}>12 day streak</div>
            </div>
          </div>
        </Card>

        {/* Goals Ring Row */}
        <Card>
          <div style={{ fontSize: 13, fontWeight: 600, color: t.muted, marginBottom: 16, letterSpacing: "0.08em" }}>TODAY'S GOALS</div>
          <div style={{ display: "flex", justifyContent: "space-around" }}>
            {goals.map((g) => (
              <div key={g.label} style={{ textAlign: "center" }}>
                <div style={{ position: "relative", display: "inline-block" }}>
                  <svg width={80} height={80} style={{ transform: "rotate(-90deg)" }}>
                    <circle cx={40} cy={40} r={32} fill="none" stroke={t.border} strokeWidth={8} />
                    <circle cx={40} cy={40} r={32} fill="none" stroke={g.color} strokeWidth={8}
                      strokeDasharray={`${Math.min(g.value / g.max, 1) * 201} 201`} strokeLinecap="round"
                      style={{ transition: "stroke-dasharray 0.8s ease" }} />
                  </svg>
                  <div style={{
                    position: "absolute", top: "50%", left: "50%",
                    transform: "translate(-50%,-50%)", textAlign: "center",
                  }}>
                    <div style={{ fontSize: 11, fontWeight: 700, color: t.text }}>{g.icon}</div>
                  </div>
                </div>
                <div style={{ fontSize: 13, fontWeight: 700, color: t.text }}>{g.label}</div>
                <div style={{ fontSize: 11, color: t.muted }}>{g.value}/{g.max}{g.unit}</div>
              </div>
            ))}
          </div>
        </Card>

        {/* Quick Stats Grid */}
        <div style={{ display: "grid", gridTemplateColumns: "1fr 1fr", gap: 12 }}>
          {[
            { label: "BMI", value: bmi, sub: bmiCat.label, color: bmiCat.color, icon: "⚖️" },
            { label: "Goal Weight", value: `${profile.goalWeight}kg`, sub: `${profile.weight - profile.goalWeight > 0 ? profile.weight - profile.goalWeight : 0}kg to go`, color: t.green, icon: "🎯" },
            { label: "Avg Attendance", value: `${Math.round(profile.subjects.reduce((a, s) => a + attendancePct(s), 0) / profile.subjects.length)}%`, sub: "All subjects", color: t.yellow, icon: "📋" },
            { label: "Study Today", value: "4.5h", sub: "Goal: 8h", color: t.accent, icon: "⏱️" },
          ].map((s) => (
            <Card key={s.label} style={{ padding: 16 }}>
              <div style={{ fontSize: 22, marginBottom: 6 }}>{s.icon}</div>
              <div style={{ fontSize: 22, fontWeight: 800, color: s.color, fontFamily: "Syne" }}>{s.value}</div>
              <div style={{ fontSize: 13, fontWeight: 600, color: t.text }}>{s.label}</div>
              <div style={{ fontSize: 11, color: t.muted }}>{s.sub}</div>
            </Card>
          ))}
        </div>

        {/* Weight Chart */}
        <Card>
          <div style={{ fontSize: 13, fontWeight: 600, color: t.muted, marginBottom: 12, letterSpacing: "0.08em" }}>WEIGHT PROGRESS</div>
          <ResponsiveContainer width="100%" height={120}>
            <LineChart data={weightLog}>
              <XAxis dataKey="date" tick={{ fill: t.muted, fontSize: 10 }} axisLine={false} tickLine={false} />
              <YAxis domain={["auto", "auto"]} tick={{ fill: t.muted, fontSize: 10 }} axisLine={false} tickLine={false} />
              <Tooltip contentStyle={{ background: t.card, border: `1px solid ${t.border}`, borderRadius: 8, color: t.text }} />
              <Line type="monotone" dataKey="w" stroke={t.accent} strokeWidth={2.5} dot={{ fill: t.accent, r: 3 }} />
            </LineChart>
          </ResponsiveContainer>
        </Card>

        {/* Habits Quick View */}
        <Card>
          <div style={{ fontSize: 13, fontWeight: 600, color: t.muted, marginBottom: 12, letterSpacing: "0.08em" }}>TODAY'S HABITS</div>
          <div style={{ display: "grid", gridTemplateColumns: "1fr 1fr 1fr", gap: 8 }}>
            {HABITS.map((h) => {
              const done = (habitLog[today()] || {})[h.id];
              return (
                <button key={h.id} className="habit-btn" onClick={() => toggleHabit(h.id)} style={{
                  padding: "12px 8px", borderRadius: 14, border: `2px solid ${done ? h.color : t.border}`,
                  background: done ? h.color + "22" : t.surface, cursor: "pointer", transition: "all 0.2s",
                }}>
                  <div style={{ fontSize: 22 }}>{h.icon}</div>
                  <div style={{ fontSize: 10, fontWeight: 600, color: done ? h.color : t.muted, marginTop: 4 }}>{h.label}</div>
                </button>
              );
            })}
          </div>
        </Card>
      </div>
    );
  };

  // ============================================================
  // FITNESS TAB
  // ============================================================
  const FitnessTab = () => (
    <div style={{ display: "flex", flexDirection: "column", gap: 16 }}>
      <h2 style={{ fontSize: 24, fontWeight: 800, color: t.text, fontFamily: "Syne" }}>Fitness Tracker</h2>

      <Card style={{ background: `linear-gradient(135deg, ${t.accent}18, ${t.pink}18)` }}>
        <div style={{ display: "flex", justifyContent: "space-between", alignItems: "center", flexWrap: "wrap", gap: 12 }}>
          <div>
            <div style={{ fontSize: 12, color: t.muted }}>Current Weight</div>
            <div style={{ fontSize: 40, fontWeight: 800, color: t.text, fontFamily: "Syne" }}>{profile.weight}<span style={{ fontSize: 18, color: t.muted }}>kg</span></div>
          </div>
          <div style={{ textAlign: "center" }}>
            <div style={{ fontSize: 12, color: t.muted }}>BMI</div>
            <div style={{ fontSize: 32, fontWeight: 800, color: bmiCat.color, fontFamily: "Syne" }}>{bmi}</div>
            <div style={{ fontSize: 12, color: bmiCat.color }}>{bmiCat.label}</div>
          </div>
          <div style={{ textAlign: "right" }}>
            <div style={{ fontSize: 12, color: t.muted }}>Goal Weight</div>
            <div style={{ fontSize: 32, fontWeight: 800, color: t.green, fontFamily: "Syne" }}>{profile.goalWeight}<span style={{ fontSize: 18, color: t.muted }}>kg</span></div>
          </div>
        </div>

        {/* Progress bar */}
        <div style={{ marginTop: 16 }}>
          <div style={{ display: "flex", justifyContent: "space-between", fontSize: 12, color: t.muted, marginBottom: 6 }}>
            <span>Progress to goal</span>
            <span style={{ color: t.green }}>{Math.round(((weightLog[0]?.w - profile.weight) / (weightLog[0]?.w - profile.goalWeight)) * 100)}%</span>
          </div>
          <div style={{ height: 8, background: t.border, borderRadius: 100, overflow: "hidden" }}>
            <div style={{
              height: "100%", borderRadius: 100,
              background: `linear-gradient(90deg, ${t.accent}, ${t.green})`,
              width: `${Math.min(((weightLog[0]?.w - profile.weight) / (weightLog[0]?.w - profile.goalWeight)) * 100, 100)}%`,
              transition: "width 0.8s ease",
            }} />
          </div>
        </div>
      </Card>

      {/* Log Weight */}
      <Card>
        <div style={{ fontSize: 13, fontWeight: 600, color: t.muted, marginBottom: 12, letterSpacing: "0.08em" }}>LOG TODAY'S WEIGHT</div>
        <div style={{ display: "flex", gap: 8 }}>
          <Input type="number" placeholder="e.g. 71.5" value={newWeight} onChange={(e) => setNewWeight(e.target.value)} style={{ flex: 1 }} />
          <button onClick={logWeight} className="action-btn" style={{
            background: t.accent, color: "#fff", border: "none", borderRadius: 12,
            padding: "10px 20px", fontWeight: 700, cursor: "pointer",
          }}>Log</button>
        </div>
      </Card>

      {/* Weight Chart */}
      <Card>
        <div style={{ fontSize: 13, fontWeight: 600, color: t.muted, marginBottom: 12, letterSpacing: "0.08em" }}>WEIGHT HISTORY</div>
        <ResponsiveContainer width="100%" height={160}>
          <LineChart data={weightLog}>
            <XAxis dataKey="date" tick={{ fill: t.muted, fontSize: 9 }} axisLine={false} tickLine={false} />
            <YAxis domain={["auto", "auto"]} tick={{ fill: t.muted, fontSize: 9 }} axisLine={false} tickLine={false} />
            <Tooltip contentStyle={{ background: t.card, border: `1px solid ${t.border}`, borderRadius: 8, color: t.text }} />
            <Line type="monotone" dataKey="w" stroke={t.accent} strokeWidth={3} dot={{ fill: t.accent, r: 4 }} />
          </LineChart>
        </ResponsiveContainer>
      </Card>

      {/* Calorie Target */}
      <Card>
        <div style={{ fontSize: 13, fontWeight: 600, color: t.muted, marginBottom: 12, letterSpacing: "0.08em" }}>DAILY CALORIE TARGET</div>
        <div style={{ display: "flex", justifyContent: "space-around" }}>
          {[
            { label: "TDEE", value: calGoal, color: t.blue },
            { label: profile.goal === "fat_loss" ? "Deficit" : "Surplus", value: profile.goal === "fat_loss" ? calGoal - 400 : calGoal + 300, color: t.green },
            { label: "Protein", value: `${Math.round(profile.weight * 1.8)}g`, color: t.orange },
          ].map((item) => (
            <div key={item.label} style={{ textAlign: "center" }}>
              <div style={{ fontSize: 22, fontWeight: 800, color: item.color, fontFamily: "Syne" }}>{item.value}</div>
              <div style={{ fontSize: 11, color: t.muted }}>{item.label}</div>
            </div>
          ))}
        </div>
      </Card>
    </div>
  );

  // ============================================================
  // CALORIE TAB
  // ============================================================
  const CalorieTab = () => {
    const filteredFoods = INDIAN_FOODS.filter((f) => f.name.toLowerCase().includes(mealSearch.toLowerCase()));
    return (
      <div style={{ display: "flex", flexDirection: "column", gap: 16 }}>
        <h2 style={{ fontSize: 24, fontWeight: 800, color: t.text, fontFamily: "Syne" }}>Calorie Tracker</h2>

        {/* Calorie Ring */}
        <Card>
          <div style={{ display: "flex", alignItems: "center", gap: 24 }}>
            <div style={{ position: "relative" }}>
              <svg width={120} height={120} style={{ transform: "rotate(-90deg)" }}>
                <circle cx={60} cy={60} r={48} fill="none" stroke={t.border} strokeWidth={10} />
                <circle cx={60} cy={60} r={48} fill="none" stroke={totalCals > calGoal ? t.pink : t.orange}
                  strokeWidth={10} strokeLinecap="round"
                  strokeDasharray={`${Math.min(totalCals / calGoal, 1) * 301} 301`}
                  style={{ transition: "stroke-dasharray 0.8s ease" }} />
              </svg>
              <div style={{
                position: "absolute", top: "50%", left: "50%",
                transform: "translate(-50%,-50%)", textAlign: "center",
              }}>
                <div style={{ fontSize: 20, fontWeight: 800, color: t.text }}>{totalCals}</div>
                <div style={{ fontSize: 10, color: t.muted }}>/ {calGoal}</div>
              </div>
            </div>
            <div style={{ flex: 1 }}>
              <div style={{ marginBottom: 8 }}>
                <div style={{ fontSize: 12, color: t.muted }}>Consumed</div>
                <div style={{ fontSize: 20, fontWeight: 700, color: t.orange }}>{totalCals} kcal</div>
              </div>
              <div style={{ marginBottom: 8 }}>
                <div style={{ fontSize: 12, color: t.muted }}>Remaining</div>
                <div style={{ fontSize: 20, fontWeight: 700, color: t.green }}>{Math.max(calGoal - totalCals, 0)} kcal</div>
              </div>
              <div>
                <div style={{ fontSize: 12, color: t.muted }}>Goal</div>
                <div style={{ fontSize: 20, fontWeight: 700, color: t.text }}>{calGoal} kcal</div>
              </div>
            </div>
          </div>
        </Card>

        {/* Meal Tabs */}
        <div style={{ display: "flex", gap: 8 }}>
          {["breakfast", "lunch", "dinner", "snacks"].map((m) => (
            <button key={m} onClick={() => setActiveMeal(m)} style={{
              flex: 1, padding: "8px 0", borderRadius: 12, border: "none", cursor: "pointer",
              background: activeMeal === m ? t.accent : t.surface,
              color: activeMeal === m ? "#fff" : t.muted,
              fontWeight: 600, fontSize: 11, textTransform: "capitalize",
            }}>{m}</button>
          ))}
        </div>

        {/* Logged foods */}
        {meals[activeMeal].length > 0 && (
          <Card style={{ padding: 12 }}>
            <div style={{ fontSize: 12, color: t.muted, marginBottom: 8, fontWeight: 600 }}>{activeMeal.toUpperCase()}</div>
            {meals[activeMeal].map((f, i) => (
              <div key={i} style={{ display: "flex", justifyContent: "space-between", padding: "6px 0", borderBottom: `1px solid ${t.border}` }}>
                <span style={{ color: t.text, fontSize: 13 }}>{f.name}</span>
                <span style={{ color: t.orange, fontWeight: 700, fontSize: 13 }}>{f.cal} kcal</span>
              </div>
            ))}
          </Card>
        )}

        {/* Food Search */}
        <Card>
          <div style={{ fontSize: 13, fontWeight: 600, color: t.muted, marginBottom: 10, letterSpacing: "0.08em" }}>ADD FOOD</div>
          <Input placeholder="Search Indian foods..." value={mealSearch} onChange={(e) => setMealSearch(e.target.value)} style={{ marginBottom: 10 }} />
          <div style={{ maxHeight: 220, overflowY: "auto", display: "flex", flexDirection: "column", gap: 4 }}>
            {filteredFoods.map((f, i) => (
              <div key={i} className="food-item" onClick={() => addFood(f)} style={{
                display: "flex", justifyContent: "space-between", alignItems: "center",
                padding: "8px 10px", borderRadius: 10, cursor: "pointer",
                background: t.surface, transition: "background 0.15s",
              }}>
                <span style={{ fontSize: 13, color: t.text }}>{f.name}</span>
                <div style={{ display: "flex", alignItems: "center", gap: 8 }}>
                  <span style={{ fontSize: 13, color: t.orange, fontWeight: 600 }}>{f.cal} kcal</span>
                  <span style={{ color: t.accent, fontWeight: 700, fontSize: 16 }}>+</span>
                </div>
              </div>
            ))}
          </div>
        </Card>
      </div>
    );
  };

  // ============================================================
  // WATER TAB
  // ============================================================
  const WaterTab = () => {
    const pct = Math.round((waterToday / waterGoal) * 100);
    return (
      <div style={{ display: "flex", flexDirection: "column", gap: 16 }}>
        <h2 style={{ fontSize: 24, fontWeight: 800, color: t.text, fontFamily: "Syne" }}>Water Tracker</h2>

        <Card style={{ textAlign: "center", padding: 32 }}>
          {/* Water bottle visualization */}
          <div style={{ position: "relative", width: 100, height: 180, margin: "0 auto 24px" }}>
            <svg width={100} height={180} viewBox="0 0 100 180">
              <defs>
                <clipPath id="bottle">
                  <path d="M30 20 Q20 20 15 35 L10 155 Q10 170 50 170 Q90 170 90 155 L85 35 Q80 20 70 20 L65 10 Q62 5 50 5 Q38 5 35 10 Z" />
                </clipPath>
                <linearGradient id="waterGrad" x1="0" y1="0" x2="0" y2="1">
                  <stop offset="0%" stopColor={t.blue} stopOpacity="0.8" />
                  <stop offset="100%" stopColor="#1565c0" stopOpacity="1" />
                </linearGradient>
              </defs>
              <path d="M30 20 Q20 20 15 35 L10 155 Q10 170 50 170 Q90 170 90 155 L85 35 Q80 20 70 20 L65 10 Q62 5 50 5 Q38 5 35 10 Z"
                fill={t.surface} stroke={t.border} strokeWidth={2} />
              <rect x={10} y={170 - (pct / 100) * 150} width={80} height={(pct / 100) * 150}
                fill="url(#waterGrad)" clipPath="url(#bottle)"
                style={{ transition: "y 0.8s ease, height 0.8s ease" }} />
              <text x={50} y={95} textAnchor="middle" fill={pct > 50 ? "#fff" : t.blue} fontSize={18} fontWeight={800}>{pct}%</text>
            </svg>
          </div>

          <div style={{ fontSize: 32, fontWeight: 800, color: t.blue, fontFamily: "Syne" }}>{waterToday} <span style={{ fontSize: 16, color: t.muted }}>/ {waterGoal} ml</span></div>
          <div style={{ fontSize: 13, color: t.muted, marginTop: 4 }}>{waterGoal - waterToday > 0 ? `${waterGoal - waterToday} ml remaining` : "🎉 Goal reached!"}</div>
        </Card>

        <Card>
          <div style={{ fontSize: 13, fontWeight: 600, color: t.muted, marginBottom: 16, letterSpacing: "0.08em" }}>QUICK ADD</div>
          <div style={{ display: "flex", gap: 10, flexWrap: "wrap" }}>
            {[150, 250, 350, 500, 750, 1000].map((ml) => (
              <button key={ml} onClick={() => addWater(ml)} className="action-btn" style={{
                flex: 1, minWidth: 70, padding: "14px 8px", borderRadius: 14,
                background: t.blue + "22", border: `1px solid ${t.blue}44`, color: t.blue,
                fontWeight: 700, fontSize: 14, cursor: "pointer", transition: "all 0.2s",
              }}>
                💧 {ml >= 1000 ? `${ml / 1000}L` : `${ml}ml`}
              </button>
            ))}
          </div>
        </Card>

        <Card>
          <div style={{ fontSize: 13, fontWeight: 600, color: t.muted, marginBottom: 12, letterSpacing: "0.08em" }}>REMINDERS</div>
          <div style={{ display: "flex", flexDirection: "column", gap: 10 }}>
            {["Every 1 hour", "Every 2 hours", "Custom"].map((r) => (
              <div key={r} style={{ display: "flex", justifyContent: "space-between", alignItems: "center", padding: "10px 12px", background: t.surface, borderRadius: 12 }}>
                <span style={{ color: t.text, fontSize: 14 }}>🔔 {r}</span>
                <div style={{ width: 44, height: 24, borderRadius: 100, background: r === "Every 1 hour" ? t.blue : t.border, cursor: "pointer", position: "relative", transition: "background 0.2s" }}>
                  <div style={{ width: 18, height: 18, borderRadius: "50%", background: "#fff", position: "absolute", top: 3, left: r === "Every 1 hour" ? 23 : 3, transition: "left 0.2s" }} />
                </div>
              </div>
            ))}
          </div>
        </Card>
      </div>
    );
  };

  // ============================================================
  // STUDY TAB
  // ============================================================
  const StudyTab = () => {
    const pomodoroTotal = pomodoroPhase === "work" ? 25 * 60 : 5 * 60;
    const pct = (studyTimer / pomodoroTotal) * 100;
    return (
      <div style={{ display: "flex", flexDirection: "column", gap: 16 }}>
        <h2 style={{ fontSize: 24, fontWeight: 800, color: t.text, fontFamily: "Syne" }}>Study Tracker</h2>

        {/* Mode Toggle */}
        <div style={{ display: "flex", background: t.surface, borderRadius: 14, padding: 4, gap: 4 }}>
          {["pomodoro", "manual"].map((m) => (
            <button key={m} onClick={() => { setTimerMode(m); setStudyTimer(0); setTimerRunning(false); }} style={{
              flex: 1, padding: "8px", borderRadius: 10, border: "none", cursor: "pointer",
              background: timerMode === m ? t.accent : "transparent",
              color: timerMode === m ? "#fff" : t.muted,
              fontWeight: 600, fontSize: 13, textTransform: "capitalize", transition: "all 0.2s",
            }}>{m === "pomodoro" ? "🍅 Pomodoro" : "⏱️ Manual"}</button>
          ))}
        </div>

        {/* Timer */}
        <Card style={{ textAlign: "center", padding: 32 }}>
          {timerMode === "pomodoro" && (
            <div style={{ fontSize: 12, color: pomodoroPhase === "work" ? t.accent : t.green, fontWeight: 700, marginBottom: 8, letterSpacing: "0.1em" }}>
              {pomodoroPhase === "work" ? "🍅 FOCUS TIME" : "☕ BREAK TIME"}
            </div>
          )}
          <div style={{ position: "relative", width: 160, height: 160, margin: "0 auto" }}>
            <svg width={160} height={160} style={{ transform: "rotate(-90deg)" }}>
              <circle cx={80} cy={80} r={68} fill="none" stroke={t.border} strokeWidth={10} />
              <circle cx={80} cy={80} r={68} fill="none" stroke={timerMode === "pomodoro" && pomodoroPhase === "break" ? t.green : t.accent}
                strokeWidth={10} strokeLinecap="round"
                strokeDasharray={`${pct / 100 * 427} 427`}
                style={{ transition: "stroke-dasharray 0.3s ease" }} />
            </svg>
            <div style={{ position: "absolute", top: "50%", left: "50%", transform: "translate(-50%,-50%)", textAlign: "center" }}>
              <div style={{ fontSize: 36, fontWeight: 800, color: t.text, fontFamily: "Syne" }}>{formatTime(studyTimer)}</div>
              {timerMode === "pomodoro" && <div style={{ fontSize: 11, color: t.muted }}>of {timerMode === "pomodoro" ? "25:00" : "∞"}</div>}
            </div>
          </div>
          <div style={{ display: "flex", gap: 12, justifyContent: "center", marginTop: 20 }}>
            <button onClick={() => setTimerRunning((r) => !r)} className="action-btn" style={{
              padding: "12px 32px", borderRadius: 100, border: "none", cursor: "pointer",
              background: timerRunning ? t.pink + "33" : t.accent, color: timerRunning ? t.pink : "#fff",
              fontWeight: 700, fontSize: 16, transition: "all 0.2s",
            }}>{timerRunning ? "⏸ Pause" : "▶ Start"}</button>
            <button onClick={() => { setStudyTimer(0); setTimerRunning(false); }} className="action-btn" style={{
              padding: "12px 16px", borderRadius: 100, border: `1px solid ${t.border}`,
              background: "transparent", color: t.muted, cursor: "pointer", fontWeight: 600,
            }}>↺ Reset</button>
          </div>
        </Card>

        {/* Weekly Chart */}
        <Card>
          <div style={{ fontSize: 13, fontWeight: 600, color: t.muted, marginBottom: 12, letterSpacing: "0.08em" }}>WEEKLY STUDY HOURS</div>
          <ResponsiveContainer width="100%" height={150}>
            <BarChart data={studyLog}>
              <XAxis dataKey="date" tick={{ fill: t.muted, fontSize: 11 }} axisLine={false} tickLine={false} />
              <YAxis tick={{ fill: t.muted, fontSize: 11 }} axisLine={false} tickLine={false} />
              <Tooltip contentStyle={{ background: t.card, border: `1px solid ${t.border}`, borderRadius: 8, color: t.text }} />
              <Bar dataKey="hours" fill={t.accent} radius={[6, 6, 0, 0]} />
            </BarChart>
          </ResponsiveContainer>
          <div style={{ display: "flex", justifyContent: "space-between", marginTop: 8 }}>
            <span style={{ fontSize: 12, color: t.muted }}>Total this week</span>
            <span style={{ fontSize: 14, fontWeight: 700, color: t.accent }}>
              {studyLog.reduce((a, b) => a + b.hours, 0).toFixed(1)} hrs
            </span>
          </div>
        </Card>
      </div>
    );
  };

  // ============================================================
  // ATTENDANCE TAB
  // ============================================================
  const AttendanceTab = () => {
    const [newSubject, setNewSubject] = useState("");
    return (
      <div style={{ display: "flex", flexDirection: "column", gap: 16 }}>
        <h2 style={{ fontSize: 24, fontWeight: 800, color: t.text, fontFamily: "Syne" }}>Attendance</h2>

        {profile.subjects.map((s) => {
          const pct = attendancePct(s);
          const bunks = bunkable(s);
          const needMore = attendance[s] ? Math.max(0, Math.ceil(0.75 * attendance[s].total) - attendance[s].present) : 0;
          return (
            <Card key={s}>
              <div style={{ display: "flex", justifyContent: "space-between", alignItems: "flex-start", marginBottom: 12 }}>
                <div>
                  <div style={{ fontSize: 16, fontWeight: 700, color: t.text }}>{s}</div>
                  <div style={{ fontSize: 12, color: t.muted }}>
                    {attendance[s]?.present || 0}/{attendance[s]?.total || 0} classes
                  </div>
                </div>
                <div style={{ textAlign: "right" }}>
                  <div style={{ fontSize: 24, fontWeight: 800, color: pct >= 75 ? t.green : t.pink, fontFamily: "Syne" }}>{pct}%</div>
                </div>
              </div>

              <div style={{ height: 8, background: t.border, borderRadius: 100, overflow: "hidden", marginBottom: 10 }}>
                <div style={{
                  height: "100%", background: pct >= 75 ? t.green : t.pink,
                  borderRadius: 100, width: `${pct}%`, transition: "width 0.6s ease",
                }} />
              </div>

              {pct >= 75
                ? <div style={{ fontSize: 12, color: t.green }}>✅ Can bunk <strong>{bunks}</strong> more {bunks === 1 ? "class" : "classes"}</div>
                : <div style={{ fontSize: 12, color: t.pink }}>⚠️ Need <strong>{needMore}</strong> more classes to reach 75%</div>}

              <div style={{ display: "flex", gap: 8, marginTop: 12 }}>
                <button onClick={() => setAttendance((prev) => ({
                  ...prev, [s]: { ...prev[s], present: (prev[s]?.present || 0) + 1, total: (prev[s]?.total || 0) + 1 },
                }))} className="action-btn" style={{
                  flex: 1, padding: "8px", borderRadius: 10, border: "none", cursor: "pointer",
                  background: t.green + "22", color: t.green, fontWeight: 700, fontSize: 12,
                }}>✓ Present</button>
                <button onClick={() => setAttendance((prev) => ({
                  ...prev, [s]: { ...prev[s], total: (prev[s]?.total || 0) + 1 },
                }))} className="action-btn" style={{
                  flex: 1, padding: "8px", borderRadius: 10, border: "none", cursor: "pointer",
                  background: t.pink + "22", color: t.pink, fontWeight: 700, fontSize: 12,
                }}>✗ Absent</button>
              </div>
            </Card>
          );
        })}
      </div>
    );
  };

  // ============================================================
  // DIET PLANNER TAB
  // ============================================================
  const DietTab = () => (
    <div style={{ display: "flex", flexDirection: "column", gap: 16 }}>
      <h2 style={{ fontSize: 24, fontWeight: 800, color: t.text, fontFamily: "Syne" }}>Diet Planner</h2>

      <Card>
        <div style={{ fontSize: 13, fontWeight: 600, color: t.muted, marginBottom: 12, letterSpacing: "0.08em" }}>YOUR GOAL</div>
        <div style={{ display: "flex", gap: 8 }}>
          {[
            { id: "fat_loss", label: "Fat Loss 🔥" },
            { id: "muscle_gain", label: "Muscle Gain 💪" },
            { id: "maintenance", label: "Maintenance ⚖️" },
          ].map((g) => (
            <button key={g.id} onClick={() => setProfile((p) => ({ ...p, goal: g.id }))} style={{
              flex: 1, padding: "10px 4px", borderRadius: 12, border: `2px solid ${profile.goal === g.id ? t.accent : t.border}`,
              background: profile.goal === g.id ? t.accentSoft : t.surface,
              color: profile.goal === g.id ? t.accent : t.muted,
              fontWeight: 600, fontSize: 11, cursor: "pointer", transition: "all 0.2s",
            }}>{g.label}</button>
          ))}
        </div>
        <button onClick={generateDietPlan} className="action-btn" style={{
          width: "100%", marginTop: 12, padding: "12px", borderRadius: 12, border: "none",
          background: t.accent, color: "#fff", fontWeight: 700, cursor: "pointer", fontSize: 14,
        }}>✨ Generate My Diet Plan</button>
      </Card>

      {dietPlan && Object.entries(dietPlan).map(([day, meals]) => (
        <Card key={day}>
          <div style={{ fontSize: 15, fontWeight: 700, color: t.accent, marginBottom: 12, fontFamily: "Syne" }}>{day}</div>
          {[["🌅 Breakfast", meals.b], ["☀️ Lunch", meals.l], ["🌙 Dinner", meals.d], ["🍎 Snacks", meals.s]].map(([label, item]) => (
            <div key={label} style={{ display: "flex", gap: 10, marginBottom: 8, padding: "8px 10px", background: t.surface, borderRadius: 10 }}>
              <span style={{ fontSize: 13, fontWeight: 600, color: t.muted, minWidth: 90 }}>{label}</span>
              <span style={{ fontSize: 13, color: t.text }}>{item}</span>
            </div>
          ))}
        </Card>
      ))}
    </div>
  );

  // ============================================================
  // MUSIC TAB
  // ============================================================
  const MusicTab = () => (
    <div style={{ display: "flex", flexDirection: "column", gap: 16 }}>
      <h2 style={{ fontSize: 24, fontWeight: 800, color: t.text, fontFamily: "Syne" }}>Focus & Music</h2>

      <Card style={{ background: `linear-gradient(135deg, #1a1a2e, #16213e)`, border: `1px solid ${t.accent}33` }}>
        <div style={{ fontSize: 13, color: t.muted, marginBottom: 4 }}>Now Playing</div>
        <div style={{ fontSize: 18, fontWeight: 700, color: t.text }}>🎵 Lo-fi Study Beats</div>
        <div style={{ fontSize: 13, color: t.muted, marginBottom: 16 }}>Chill Hip-Hop Mix • 2h 34m</div>
        <div style={{ height: 4, background: t.border, borderRadius: 100, overflow: "hidden", marginBottom: 12 }}>
          <div style={{ width: "38%", height: "100%", background: `linear-gradient(90deg, ${t.accent}, ${t.pink})`, borderRadius: 100 }} />
        </div>
        <div style={{ display: "flex", justifyContent: "center", gap: 20, alignItems: "center" }}>
          {["⏮", "⏸", "⏭"].map((ctrl) => (
            <button key={ctrl} className="action-btn" style={{
              width: ctrl === "⏸" ? 52 : 40, height: ctrl === "⏸" ? 52 : 40,
              borderRadius: "50%", border: "none", cursor: "pointer",
              background: ctrl === "⏸" ? t.accent : t.surface,
              color: ctrl === "⏸" ? "#fff" : t.muted, fontSize: ctrl === "⏸" ? 20 : 16,
            }}>{ctrl}</button>
          ))}
        </div>
      </Card>

      <div style={{ fontSize: 13, fontWeight: 600, color: t.muted, letterSpacing: "0.08em" }}>FOCUS PLAYLISTS</div>
      <div style={{ display: "grid", gridTemplateColumns: "1fr 1fr", gap: 12 }}>
        {FOCUS_PLAYLISTS.map((p) => (
          <a key={p.name} href={`https://www.youtube.com/results?search_query=${encodeURIComponent(p.query)}`}
            target="_blank" rel="noopener noreferrer" style={{ textDecoration: "none" }}>
            <Card style={{ padding: 16, cursor: "pointer", border: `1px solid ${p.color}33`, transition: "all 0.2s" }}>
              <div style={{ fontSize: 28, marginBottom: 8 }}>{p.icon}</div>
              <div style={{ fontSize: 13, fontWeight: 700, color: t.text }}>{p.name}</div>
              <div style={{ fontSize: 11, color: p.color, marginTop: 4 }}>▶ Open on YouTube</div>
            </Card>
          </a>
        ))}
      </div>

      <Card>
        <div style={{ fontSize: 13, fontWeight: 600, color: t.muted, marginBottom: 12, letterSpacing: "0.08em" }}>YOUTUBE QUICK SEARCH</div>
        <div style={{ display: "flex", gap: 8 }}>
          <Input placeholder="Search music, playlists..." id="ytSearch" />
          <button className="action-btn" onClick={() => {
            const q = document.getElementById("ytSearch").value;
            if (q) window.open(`https://www.youtube.com/results?search_query=${encodeURIComponent(q)}`, "_blank");
          }} style={{
            background: "#ff0000", color: "#fff", border: "none", borderRadius: 12,
            padding: "10px 16px", fontWeight: 700, cursor: "pointer", whiteSpace: "nowrap",
          }}>▶ YouTube</button>
        </div>
      </Card>
    </div>
  );

  // ============================================================
  // PROFILE TAB
  // ============================================================
  const ProfileTab = () => (
    <div style={{ display: "flex", flexDirection: "column", gap: 16 }}>
      <h2 style={{ fontSize: 24, fontWeight: 800, color: t.text, fontFamily: "Syne" }}>Profile</h2>

      <Card style={{ textAlign: "center", padding: 24 }}>
        <div style={{
          width: 80, height: 80, borderRadius: "50%", margin: "0 auto 12px",
          background: `linear-gradient(135deg, ${t.accent}, ${t.pink})`,
          display: "flex", alignItems: "center", justifyContent: "center",
          fontSize: 32, color: "#fff", fontWeight: 800,
        }}>{profile.name[0]}</div>
        <div style={{ fontSize: 22, fontWeight: 800, color: t.text, fontFamily: "Syne" }}>{profile.name}</div>
        <div style={{ fontSize: 13, color: t.muted }}>Student • {profile.age} years</div>
        <div style={{ display: "flex", justifyContent: "center", gap: 6, marginTop: 12, flexWrap: "wrap" }}>
          {[`Height: ${profile.height}cm`, `Weight: ${profile.weight}kg`, `BMI: ${bmi}`].map((s) => (
            <span key={s} style={{ padding: "4px 12px", background: t.accentSoft, color: t.accent, borderRadius: 100, fontSize: 12, fontWeight: 600 }}>{s}</span>
          ))}
        </div>
      </Card>

      {[
        { label: "Full Name", key: "name", type: "text" },
        { label: "Age", key: "age", type: "number" },
        { label: "Height (cm)", key: "height", type: "number" },
        { label: "Weight (kg)", key: "weight", type: "number" },
        { label: "Goal Weight (kg)", key: "goalWeight", type: "number" },
      ].map((field) => (
        <Card key={field.key} style={{ padding: "12px 16px" }}>
          <div style={{ fontSize: 11, color: t.muted, fontWeight: 600, marginBottom: 6, letterSpacing: "0.08em" }}>{field.label.toUpperCase()}</div>
          <Input type={field.type} value={profile[field.key]}
            onChange={(e) => setProfile((p) => ({ ...p, [field.key]: field.type === "number" ? parseFloat(e.target.value) : e.target.value }))} />
        </Card>
      ))}

      <Card style={{ padding: "12px 16px" }}>
        <div style={{ fontSize: 11, color: t.muted, fontWeight: 600, marginBottom: 6, letterSpacing: "0.08em" }}>ACTIVITY LEVEL</div>
        <select value={profile.activity} onChange={(e) => setProfile((p) => ({ ...p, activity: e.target.value }))} style={{
          width: "100%", background: t.surface, border: `1px solid ${t.border}`, borderRadius: 12,
          padding: "10px 14px", color: t.text, fontSize: 14, outline: "none",
        }}>
          <option value="sedentary">Sedentary (desk job)</option>
          <option value="light">Lightly Active (1-3x/week)</option>
          <option value="moderate">Moderately Active (3-5x/week)</option>
          <option value="active">Very Active (6-7x/week)</option>
        </select>
      </Card>

      {/* Dark mode toggle */}
      <Card style={{ padding: "16px 20px" }}>
        <div style={{ display: "flex", justifyContent: "space-between", alignItems: "center" }}>
          <div>
            <div style={{ fontSize: 14, fontWeight: 600, color: t.text }}>{darkMode ? "🌙 Dark Mode" : "☀️ Light Mode"}</div>
            <div style={{ fontSize: 12, color: t.muted }}>App appearance</div>
          </div>
          <button onClick={() => setDarkMode(!darkMode)} style={{
            width: 52, height: 28, borderRadius: 100, border: "none", cursor: "pointer",
            background: darkMode ? t.accent : t.border, transition: "background 0.3s", position: "relative",
          }}>
            <div style={{
              width: 22, height: 22, borderRadius: "50%", background: "#fff",
              position: "absolute", top: 3, left: darkMode ? 27 : 3, transition: "left 0.3s",
            }} />
          </button>
        </div>
      </Card>
    </div>
  );

  // ============================================================
  // HABITS TAB
  // ============================================================
  const HabitsTab = () => {
    const todayLog = habitLog[today()] || {};
    const doneCount = Object.values(todayLog).filter(Boolean).length;
    return (
      <div style={{ display: "flex", flexDirection: "column", gap: 16 }}>
        <div style={{ display: "flex", justifyContent: "space-between", alignItems: "center" }}>
          <h2 style={{ fontSize: 24, fontWeight: 800, color: t.text, fontFamily: "Syne" }}>Habits</h2>
          <div style={{ fontSize: 14, color: t.accent, fontWeight: 700 }}>{doneCount}/{HABITS.length} today</div>
        </div>

        {doneCount === HABITS.length && (
          <Card style={{ background: `linear-gradient(135deg, ${t.green}22, ${t.accent}22)`, textAlign: "center", padding: 20 }}>
            <div style={{ fontSize: 32 }}>🎉</div>
            <div style={{ fontSize: 16, fontWeight: 700, color: t.green }}>All habits completed!</div>
            <div style={{ fontSize: 13, color: t.muted }}>Incredible work today</div>
          </Card>
        )}

        {HABITS.map((h) => {
          const done = todayLog[h.id];
          return (
            <button key={h.id} className="habit-btn" onClick={() => toggleHabit(h.id)} style={{
              display: "flex", justifyContent: "space-between", alignItems: "center",
              padding: "16px 20px", borderRadius: 18, border: `2px solid ${done ? h.color : t.border}`,
              background: done ? h.color + "18" : t.card, cursor: "pointer", transition: "all 0.25s",
              width: "100%", textAlign: "left",
            }}>
              <div style={{ display: "flex", alignItems: "center", gap: 14 }}>
                <span style={{ fontSize: 28 }}>{h.icon}</span>
                <div>
                  <div style={{ fontSize: 15, fontWeight: 700, color: done ? h.color : t.text }}>{h.label}</div>
                  <div style={{ fontSize: 12, color: t.muted }}>🔥 {streaks[h.id] || 0} day streak</div>
                </div>
              </div>
              <div style={{
                width: 28, height: 28, borderRadius: "50%",
                background: done ? h.color : t.surface,
                border: `2px solid ${done ? h.color : t.border}`,
                display: "flex", alignItems: "center", justifyContent: "center",
                color: done ? "#fff" : t.muted, fontWeight: 700, fontSize: 14, transition: "all 0.2s",
              }}>{done ? "✓" : ""}</div>
            </button>
          );
        })}

        {/* Streak chart */}
        <Card>
          <div style={{ fontSize: 13, fontWeight: 600, color: t.muted, marginBottom: 12, letterSpacing: "0.08em" }}>STREAKS OVERVIEW</div>
          <div style={{ display: "flex", flexDirection: "column", gap: 10 }}>
            {HABITS.map((h) => (
              <div key={h.id} style={{ display: "flex", alignItems: "center", gap: 10 }}>
                <span style={{ fontSize: 16, width: 24 }}>{h.icon}</span>
                <div style={{ flex: 1, height: 8, background: t.border, borderRadius: 100, overflow: "hidden" }}>
                  <div style={{ height: "100%", background: h.color, borderRadius: 100, width: `${Math.min((streaks[h.id] || 0) / 30 * 100, 100)}%`, transition: "width 0.6s ease" }} />
                </div>
                <span style={{ fontSize: 13, fontWeight: 700, color: h.color, minWidth: 40 }}>{streaks[h.id] || 0}d</span>
              </div>
            ))}
          </div>
        </Card>
      </div>
    );
  };

  // ============================================================
  // TAB ROUTER
  // ============================================================
  const tabs = [
    { id: "dashboard", icon: "⚡", label: "Home" },
    { id: "fitness", icon: "⚖️", label: "Fitness" },
    { id: "calories", icon: "🔥", label: "Calories" },
    { id: "water", icon: "💧", label: "Water" },
    { id: "study", icon: "📚", label: "Study" },
    { id: "attendance", icon: "📋", label: "Classes" },
    { id: "diet", icon: "🥗", label: "Diet" },
    { id: "habits", icon: "✅", label: "Habits" },
    { id: "music", icon: "🎵", label: "Music" },
    { id: "profile", icon: "👤", label: "Profile" },
  ];

  const renderTab = () => {
    switch (activeTab) {
      case "dashboard": return <DashboardTab />;
      case "fitness": return <FitnessTab />;
      case "calories": return <CalorieTab />;
      case "water": return <WaterTab />;
      case "study": return <StudyTab />;
      case "attendance": return <AttendanceTab />;
      case "diet": return <DietTab />;
      case "habits": return <HabitsTab />;
      case "music": return <MusicTab />;
      case "profile": return <ProfileTab />;
      default: return <DashboardTab />;
    }
  };

  return (
    <div style={{ background: t.bg, minHeight: "100vh", color: t.text, fontFamily: "'DM Sans', sans-serif" }}>
      <Confetti active={confetti} />

      {/* Mobile-style container */}
      <div style={{ maxWidth: 430, margin: "0 auto", minHeight: "100vh", display: "flex", flexDirection: "column", position: "relative" }}>

        {/* Status Bar */}
        <div style={{ background: t.bg, padding: "12px 20px 0", display: "flex", justifyContent: "space-between", alignItems: "center" }}>
          <span style={{ fontSize: 13, fontWeight: 600, color: t.muted }}>{new Date().toLocaleDateString("en-IN", { weekday: "short", day: "numeric", month: "short" })}</span>
          <div style={{ display: "flex", gap: 6, alignItems: "center" }}>
            <button onClick={() => setDarkMode(!darkMode)} style={{
              background: "none", border: "none", cursor: "pointer", fontSize: 16, color: t.muted,
            }}>{darkMode ? "☀️" : "🌙"}</button>
            <span style={{ fontSize: 13, color: t.muted }}>📶 🔋</span>
          </div>
        </div>

        {/* Content */}
        <div style={{ flex: 1, padding: "16px 16px 90px", overflowY: "auto" }}>
          {renderTab()}
        </div>

        {/* Bottom Nav */}
        <div style={{
          position: "fixed", bottom: 0, left: "50%", transform: "translateX(-50%)",
          width: "100%", maxWidth: 430, background: t.surface,
          borderTop: `1px solid ${t.border}`, padding: "6px 4px",
          display: "flex", justifyContent: "space-around", zIndex: 100,
          backdropFilter: "blur(20px)",
        }}>
          {tabs.map((tab) => <TabBtn key={tab.id} {...tab} />)}
        </div>
      </div>
    </div>
  );
}
