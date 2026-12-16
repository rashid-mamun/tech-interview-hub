---
sidebar_position: 1
title: 'Modules and Packages'
---

## 11. `dependencies` আর `peerDependencies`-এর পার্থক্য কী?

**`dependencies`** হলো সেইসব package যেগুলো আপনার project runtime-এ সরাসরি দরকার হয়। যেমন `express`, `react` ইত্যাদি। `npm install` করলে এগুলো আপনার `node_modules`-এ install হয়।

**`peerDependencies`** হলো এমন package যেগুলো আপনার library বা plugin-এর জন্য দরকার, কিন্তু আপনি চান সেগুলো **host project** নিজে install করুক — আপনি করবেন না। উদাহরণ: আপনি একটা React component library বানাচ্ছেন। আপনি `react`-কে `peerDependency` হিসেবে রাখবেন, কারণ user-এর project-এ React আলরেডি থাকবে — দুইটা আলাদা copy থাকলে conflict হবে।

```json
// আপনার library-র package.json
{
  "peerDependencies": {
    "react": ">=17.0.0"
  }
}
```

### Peer dependency install না হলে কী হয়?

**npm v7+** এ peer dependency automatically install হয়। কিন্তু আগের version-এ বা যদি manually skip করা হয়:
- Warning বা error দেখাবে
- Runtime-এ `Module not found` error আসতে পারে
- Unexpected behavior হতে পারে কারণ সঠিক version পাচ্ছে না

---

## 12. Yarn কী, এবং npm থেকে কীভাবে আলাদা?

**Yarn** হলো Facebook-এর তৈরি একটি alternative package manager, যেটা npm-এর কিছু সমস্যা সমাধানের জন্য আনা হয়েছিল।

| বিষয় | npm | Yarn |
|---|---|---|
| **Speed** | তুলনামূলক ধীর (আগে; npm v7+ থেকে অনেকটা কাছাকাছি) | Parallel install করে, তাই ঐতিহাসিকভাবে দ্রুত |
| **Lock file** | `package-lock.json` | `yarn.lock` |
| **Offline cache** | সীমিত | শক্তিশালী offline cache |
| **Workspaces** | আছে (npm v7+ থেকে) | আগে থেকেই mature support |
| **Integrity/Checksum verification** | আছে — `package-lock.json`-এ SRI hash (npm v5+ থেকে) | আছে — `yarn.lock`-এ checksum |
| **Vulnerability scanning** | `npm audit` | `yarn audit` |

Yarn-এর `yarn.lock` file exact versions lock করে রাখে, ফলে যেকোনো machine-এ same dependency tree পাওয়া যায়। আধুনিক npm-ও এখন অনেক কাছাকাছি এসে গেছে (npm-এর `package-lock.json`-ও checksum verify করে এবং `npm audit` দিয়ে vulnerability scan করা যায়), কিন্তু Yarn-এর **Plug'n'Play (PnP)** mode `node_modules` ছাড়াই কাজ করতে পারে — এটা এখনও একটা বড় পার্থক্য।

---

## 13. `node_modules` folder-এর কাজ কী?

`node_modules` হলো সেই folder যেখানে আপনার project-এর সব installed dependency-গুলো রাখা হয়। `npm install` দিলে `package.json`-এ listed সব package এখানে download হয়।

এটা usually `.gitignore`-এ রাখা হয়, কারণ এটা অনেক বড় হয় এবং যে কেউ `npm install` দিয়ে recreate করতে পারে।

### Production-এ `node_modules` size কীভাবে optimize করবেন?

কয়েকটা কার্যকর উপায়:

**১. শুধু production dependency install করুন:**
```bash
npm install --omit=dev
# অথবা আগের syntax
npm install --production
```

**২. `devDependencies` সঠিকভাবে আলাদা রাখুন** — testing tools, bundler, linter এগুলো `devDependencies`-এ রাখুন, `dependencies`-এ না।

**৩. Bundle করুন** — Webpack, esbuild, Rollup ব্যবহার করে সব code একটা optimized file-এ নিয়ে আসুন, তাহলে production-এ `node_modules` আর লাগে না।

**৪. `npm prune`** — unnecessary package remove করে।

**৫. Package audit করুন** — `depcheck` দিয়ে unused dependency খুঁজে বের করুন।

---

### Deeply nested `node_modules`-এর সমস্যা কী ছিল, এবং npm v3+ কীভাবে ঠিক করলো?

**পুরনো সমস্যা (npm v1/v2):**

npm আগে dependency-গুলো nested করে রাখত। মানে:

```text
node_modules/
  package-A/
    node_modules/
      lodash@3.0/
  package-B/
    node_modules/
      lodash@3.0/    ← same package, duplicate!
        node_modules/
          package-C/
            node_modules/
              ...     ← আরো গভীর!
```

এতে দুটো বড় সমস্যা হতো:
- **Duplicate packages** — same package বারবার install হতো, size বিশাল হয়ে যেত
- **Windows path limit** — Windows-এ maximum path length `260 characters`, কিন্তু deeply nested `node_modules` সেটা পার হয়ে যেত, ফলে file কাজ করত না

**npm v3+ এর সমাধান — Flat installation:**

npm v3 থেকে **hoisting** চালু হলো। সব package যতটা সম্ভব top-level `node_modules`-এ রাখা হয়:

```text
node_modules/
  lodash@3.0/     ← একটাই copy, সবাই share করে
  package-A/
  package-B/
  package-C/
```

শুধুমাত্র **version conflict** হলে nested রাখে:

```text
node_modules/
  lodash@4.0/       ← package-A এর জন্য (top-level)
  package-A/
  package-B/
    node_modules/
      lodash@3.0/   ← package-B এর আলাদা version দরকার, তাই nested
```

এতে duplication কমে, path ছোট থাকে, এবং performance ভালো হয়। উপরের diagram-এ দেখতে পাচ্ছেন npm v1/v2-তে `lodash` দুইবার install হচ্ছে, কিন্তু npm v3+-এ একবারই top-level-এ রাখা হয়েছে এবং সবাই সেটা share করছে।