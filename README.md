# to-do-list
import { createFileRoute, Link } from "@tanstack/react-router";
import { ArrowRight, Check } from "lucide-react";

import { Button } from "@/components/ui/button";

const TITLE = "Daylist — a simple to-do list";
const DESCRIPTION =
  "Daylist is a calm, simple to-do list. Add tasks, tick them off, and keep your day clear.";

// The home route ships no og:image, so serve-time hosting can inject the
// project's social preview (explicit og:image or latest screenshot).
export const Route = createFileRoute("/")({
  head: () => ({
    meta: [
      { title: TITLE },
      { name: "description", content: DESCRIPTION },
      { property: "og:title", content: TITLE },
      { property: "og:description", content: DESCRIPTION },
      { property: "og:type", content: "website" },
      { name: "twitter:card", content: "summary_large_image" },
    ],
  }),
  component: Index,
});

const SAMPLE = [
  { text: "Water the plants", done: true },
  { text: "Call the bank", done: false },
  { text: "Plan the weekend", done: false },
];

function Index() {
  return (
    <main className="flex min-h-screen items-center bg-background px-4 py-16">
      <div className="mx-auto w-full max-w-xl">
        <p className="text-sm font-medium tracking-wide text-primary uppercase">
          A simple to-do list
        </p>
        <h1 className="mt-2 font-display text-6xl font-semibold tracking-tight text-foreground sm:text-7xl">
          Daylist
        </h1>
        <p className="mt-4 max-w-md text-lg text-muted-foreground">
          Write down what needs doing, tick it off, and find your list waiting on any device.
        </p>

        <div className="mt-8">
          <Button asChild className="h-12 rounded-xl px-6 text-base">
            <Link to="/tasks">
              Open my list
              <ArrowRight className="size-5" aria-hidden />
            </Link>
          </Button>
        </div>

        <ul
          aria-hidden="true"
          className="mt-12 overflow-hidden rounded-2xl border border-border bg-card shadow-sheet"
        >
          {SAMPLE.map((item) => (
            <li
              key={item.text}
              className="flex items-center gap-3 border-b border-border px-4 py-4 last:border-b-0"
            >
              <span
                className={
                  "flex size-5 shrink-0 items-center justify-center rounded-full border " +
                  (item.done
                    ? "border-primary bg-primary text-primary-foreground"
                    : "border-primary")
                }
              >
                {item.done && <Check className="size-3.5" />}
              </span>
              <span
                className={item.done ? "text-muted-foreground line-through" : "text-foreground"}
              >
                {item.text}
              </span>
            </li>
          ))}
        </ul>
      </div>
    </main>
  );
}
