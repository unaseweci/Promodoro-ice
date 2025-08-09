import React, { useEffect, useRef, useState } from "react";
import { motion, AnimatePresence } from "framer-motion";

// Pomodoro Reading Timer
// - 25 minutes work / 5 minutes break default
// - Green theme with a growing tree svg that grows with progress
// - Tailwind CSS classes used for styling

export default function PomodoroReadingTimer() {
  const WORK_DEFAULT = 25 * 60; // seconds
  const BREAK_DEFAULT = 5 * 60; // seconds

  const [isRunning, setIsRunning] = useState(false);
  const [isWork, setIsWork] = useState(true);
  const [secondsLeft, setSecondsLeft] = useState(() => {
    // restore from localStorage if available
    try {
      const saved = JSON.parse(localStorage.getItem("prt_state"));
      if (saved) {
        return saved.secondsLeft ?? WORK_DEFAULT;
      }
    } catch (e) {}
    return WORK_DEFAULT;
  });
  const [workLength, setWorkLength] = useState(() => {
    try {
      const saved = JSON.parse(localStorage.getItem("prt_state"));
      if (saved) return saved.workLength ?? WORK_DEFAULT;
    } catch (e) {}
    return WORK_DEFAULT;
  });
  const [breakLength, setBreakLength] = useState(() => {
    try {
      const saved = JSON.parse(localStorage.getItem("prt_state"));
      if (saved) return saved.breakLength ?? BREAK_DEFAULT;
    } catch (e) {}
    return BREAK_DEFAULT;
  });
  const [roundsCompleted, setRoundsCompleted] = useState(() => {
    try {
      const saved = JSON.parse(localStorage.getItem("prt_state"));
      if (saved) return saved.roundsCompleted ?? 0;
    } catch (e) {}
    return 0;
  });

  const tickRef = useRef(null);

  useEffect(() => {
    // save state
    const state = { secondsLeft, workLength, breakLength, roundsCompleted };
    localStorage.setItem("prt_state", JSON.stringify(state));
  }, [secondsLeft, workLength, breakLength, roundsCompleted]);

  useEffect(() => {
    if (!isRunning) return;
    tickRef.current = setInterval(() => {
      setSecondsLeft((s) => s - 1);
    }, 1000);
    return () => clearInterval(tickRef.current);
  }, [isRunning]);

  useEffect(() => {
    if (secondsLeft <= 0) {
      // swap mode
      playBell();
      if (isWork) {
        setIsWork(false);
        setSecondsLeft(breakLength);
        setRoundsCompleted((r) => r + 1);
      } else {
        setIsWork(true);
        setSecondsLeft(workLength);
      }
    }
  }, [secondsLeft, isWork, breakLength, workLength]);

  function toggleStart() {
    setIsRunning((r) => !r);
  }

  function reset() {
    setIsRunning(false);
    setIsWork(true);
    setSecondsLeft(workLength);
    setRoundsCompleted(0);
  }

  function formatTime(sec) {
    const m = Math.floor(Math.max(0, sec) / 60)
      .toString()
      .padStart(2, "0");
    const s = Math.floor(Math.max(0, sec) % 60)
      .toString()
      .padStart(2, "0");
    return `${m}:${s}`;
  }

  // visual progress 0..1
  const total = isWork ? workLength : breakLength;
  const progress = 1 - Math.max(0, secondsLeft) / total;

  // Simple bell using WebAudio
  function playBell() {
    try {
      const ctx = new (window.AudioContext || window.webkitAudioContext)();
      const o = ctx.createOscillator();
      const g = ctx.createGain();
      o.type = "sine";
      o.frequency.setValueAtTime(880, ctx.currentTime);
      g.gain.setValueAtTime(0.001, ctx.currentTime);
      g.gain.exponentialRampToValueAtTime(0.25, ctx.currentTime + 0.01);
      o.connect(g);
      g.connect(ctx.destination);
      o.start();
      o.frequency.exponentialRampToValueAtTime(440, ctx.currentTime + 0.25);
      g.gain.exponentialRampToValueAtTime(0.001, ctx.currentTime + 0.6);
      o.stop(ctx.currentTime + 0.7);
    } catch (e) {
      // fallback: do nothing
    }
  }

  // Handlers to change durations (in minutes)
  function changeWork(deltaMinutes) {
    const next = Math.max(1, workLength + deltaMinutes * 60);
    setWorkLength(next);
    if (isWork) setSecondsLeft(next);
  }
  function changeBreak(deltaMinutes) {
    const next = Math.max(1, breakLength + deltaMinutes * 60);
    setBreakLength(next);
    if (!isWork) setSecondsLeft(next);
  }

  return (
    <div className="min-h-screen bg-gradient-to-b from-green-50 to-green-100 flex items-center justify-center p-6">
      <div className="max-w-3xl w-full bg-white/70 backdrop-blur-md rounded-2xl shadow-2xl p-6 md:p-10 border border-green-200">
        <div className="flex flex-col md:flex-row gap-6">
          {/* Left: Tree & progress */}
          <div className="flex-1 flex flex-col items-center justify-center">
            <div className="w-64 h-64 flex items-center justify-center relative">
              {/* circular progress ring */}
              <svg viewBox="0 0 120 120" className="w-64 h-64">
                <defs>
                  <linearGradient id="g1" x1="0%" x2="100%">
                    <stop offset="0%" stopColor="#16a34a" />
                    <stop offset="100%" stopColor="#4ade80" />
                  </linearGradient>
                </defs>
                <circle cx="60" cy="60" r="52" stroke="#ecfdf5" strokeWidth="16" fill="none" />
                <circle
                  cx="60"
                  cy="60"
                  r="52"
                  stroke="url(#g1)"
                  strokeWidth="16"
                  strokeLinecap="round"
                  fill="none"
                  strokeDasharray={Math.PI * 2 * 52}
                  strokeDashoffset={(1 - progress) * Math.PI * 2 * 52}
                  transform="rotate(-90 60 60)"
                />
              </svg>

              {/* Tree: grows with progress */}
              <motion.div
                initial={{ scale: 0.6 }}
                animate={{ scale: 0.6 + progress * 0.6 }}
                transition={{ type: "spring", stiffness: 80, damping: 12 }}
                className="absolute w-40 h-40 flex items-end justify-center pointer-events-none"
                aria-hidden
              >
                <TreeSVG />
              </motion.div>
            </div>

            <div className="mt-4 text-center">
              <div className="text-sm text-green-700 font-medium">
                {isWork ? "เวลาอ่าน" : "เวลาพัก"}
              </div>
              <div className="text-4xl md:text-5xl font-bold text-green-900 tracking-tight mt-1">
                {formatTime(secondsLeft)}
              </div>
              <div className="mt-2 text-sm text-green-600">รอบที่เสร็จแล้ว: {roundsCompleted}</div>

              <div className="mt-4 flex gap-3 justify-center">
                <button
                  onClick={toggleStart}
                  className="px-5 py-2 rounded-full bg-green-600 text-white font-semibold shadow hover:shadow-md"
                >
                  {isRunning ? "หยุดชั่วคราว" : "เริ่ม"}
                </button>
                <button onClick={reset} className="px-4 py-2 rounded-full border border-green-200 text-green-700">
                  รีเซ็ต
                </button>
              </div>
            </div>
          </div>

          {/* Right: Controls */}
          <div className="w-full md:w-80 flex-shrink-0 flex flex-col gap-4">
            <div className="p-4 rounded-xl bg-green-50 border border-green-100">
              <div className="text-sm text-green-700 font-semibold mb-2">ตั้งค่าเวลา</div>

              <div className="flex items-center justify-between gap-3">
                <div>
                  <div className="text-xs text-green-600">เวลาอ่าน (นาที)</div>
                  <div className="text-lg font-bold text-green-900">{Math.round(workLength / 60)}</div>
                </div>
                <div className="flex gap-2">
                  <button
                    onClick={() => changeWork(-5)}
                    className="px-3 py-1 rounded-md border border-green-200 text-green-700"
                  >
                    -5
                  </button>
                  <button
                    onClick={() => changeWork(-1)}
                    className="px-3 py-1 rounded-md border border-green-200 text-green-700"
                  >
                    -1
                  </button>
                  <button
                    onClick={() => changeWork(1)}
                    className="px-3 py-1 rounded-md border border-green-200 text-green-700"
                  >
                    +1
                  </button>
                  <button
                    onClick={() => changeWork(5)}
                    className="px-3 py-1 rounded-md border border-green-200 text-green-700"
                  >
                    +5
                  </button>
                </div>
              </div>

              <hr className="my-3 border-green-100" />

              <div className="flex items-center justify-between gap-3">
                <div>
                  <div className="text-xs text-green-600">เวลาพัก (นาที)</div>
                  <div className="text-lg font-bold text-green-900">{Math.round(breakLength / 60)}</div>
                </div>
                <div className="flex gap-2">
                  <button
                    onClick={() => changeBreak(-1)}
                    className="px-3 py-1 rounded-md border border-green-200 text-green-700"
                  >
                    -1
                  </button>
                  <button
                    onClick={() => changeBreak(1)}
                    className="px-3 py-1 rounded-md border border-green-200 text-green-700"
                  >
                    +1
                  </button>
                </div>
              </div>
            </div>

            <div className="p-4 rounded-xl bg-white border border-green-100">
              <div className="text-sm text-green-700 font-semibold mb-2">เคล็ดลับการอ่าน</div>
              <ul className="text-sm text-green-600 list-disc list-inside">
                <li>ปิดการแจ้งเตือนมือถือในช่วงเวลาอ่าน</li>
                <li>ตั้งเป้าหนังสือหรือบทที่ต้องการอ่านในแต่ละรอบ</li>
                <li>ใช้เวลาพักเคลื่อนไหวเล็กน้อย และยืดเส้นยืดสาย</li>
              </ul>
            </div>

            <div className="text-xs text-green-500 text-center">ทำงานได้ดี — ต้นไม้ของคุณจะเติบโตเมื่อคุณอ่านจนครบรอบ 🌱</div>
          </div>
        </div>

        <div className="mt-6 text-center text-xs text-green-400">บันทึกสถานะจะถูกเก็บไว้บนเบราว์เซอร์ของคุณ</div>
      </div>
    </div>
  );
}

function TreeSVG() {
  return (
    <svg viewBox="0 0 120 160" className="w-32 h-40" preserveAspectRatio="xMidYMax meet">
      {/* trunk */}
      <rect x="52" y="90" width="16" height="40" rx="4" fill="#8b5e3c" />

      {/* roots (decorative) */}
      <path d="M40 130 C50 120, 70 120, 80 130" fill="none" stroke="#7a4f33" strokeWidth="3" strokeLinecap="round" />

      {/* leaves */}
      <g>
        <ellipse cx="60" cy="60" rx="36" ry="36" fill="#16a34a" opacity="0.98" />
        <ellipse cx="76" cy="48" rx="22" ry="18" fill="#22c55e" opacity="0.95" />
        <ellipse cx="44" cy="48" rx="20" ry="16" fill="#22c55e" opacity="0.95" />
        <ellipse cx="60" cy="36" rx="18" ry="14" fill="#86efac" opacity="0.98" />
      </g>

      {/* little sparkles */}
      <g fill="#bbf7d0" opacity="0.9">
        <circle cx="40" cy="40" r="2" />
        <circle cx="90" cy="56" r="1.5" />
        <circle cx="60" cy="20" r="1.8" />
      </g>
    </svg>
  );
}
