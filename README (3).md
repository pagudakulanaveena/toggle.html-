# toggle.html
import { useEffect, useState } from "react";

type Theme = "light" | "dark";

const THEME_KEY = "student_theme";

function getInitialTheme(): Theme {
  if (typeof window === "undefined") return "light";
  const stored = localStorage.getItem(THEME_KEY) as Theme | null;
  if (stored === "light" || stored === "dark") return stored;
  const prefersDark =
    typeof window.matchMedia === "function" &&
    window.matchMedia("(prefers-color-scheme: dark)").matches;
  return prefersDark ? "dark" : "light";
}

/**
 * useTheme hook
 * - Returns current theme and a toggle function
 * - Persists changes to localStorage and sets data-theme attribute on <html>
 */
export default function useTheme() {
  const [theme, setTheme] = useState<Theme>(getInitialTheme);

  useEffect(() => {
    try {
      document.documentElement.setAttribute("data-theme", theme);
      localStorage.setItem(THEME_KEY, theme);
    } catch (e) {
      // Ignore storage errors (e.g., privacy modes)
      // console.warn("Could not persist theme:", e);
    }
  }, [theme]);

  const toggleTheme = () => setTheme((t) => (t === "light" ? "dark" : "light"));

  return { theme, toggleTheme, setTheme };
}
