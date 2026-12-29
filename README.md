<img src="./assets/lake-charles.png" alt="Hey, I’m Fidel. Full-stack developer in Lake Charles, Louisiana." width="100%" />

[**Portfolio**](https://fidel-portfolio-eta.vercel.app/) · [**Résumé**](https://fidel-portfolio-eta.vercel.app/assets/fidel-anyanwu-resume.pdf) · [**LinkedIn**](https://www.linkedin.com/in/fidel-anyanwu-98a34124b/) · [**Email me**](mailto:fanyanwu21@gmail.com)

At McNeese, I helped students debug their JavaScript games as a teaching assistant. By senior year, I was writing Python to shut down a server on purpose for our capstone, FaultLab.

I graduated from McNeese State University in December 2026 with a B.S. in Computer Science. I’m looking for an entry-level role in **software engineering or testing**.

## Two projects I’d show you first

<p>
  <a href="https://datadock-fidel2197.vercel.app/"><img width="48%" src="./assets/project-datadock.png" alt="Try DataDock, my CSV cleanup app" /></a>
  <a href="https://fidel-portfolio-eta.vercel.app/faultlab.html#fl-demo"><img width="51%" src="./assets/faultlab-results.png" alt="See the FaultLab request timeline from Chidera Chuka’s demo recording" /></a>
</p>

### [DataDock](https://github.com/Fidel2197/DataDock) · CSV cleanup

<sub>React · TypeScript · FastAPI · PostgreSQL</sub>

I built DataDock to clean up messy CSVs while keeping the original file intact. You can try it without an account using **Open example**.

I replaced a row-by-row loop with pandas operations for finding blanks, extra spaces and duplicates. In a local benchmark on 10,000 rows, those checks went from **284 ms to 25 ms** (median of five runs). Both versions flagged the same issues.

[Try DataDock](https://datadock-fidel2197.vercel.app/) · [See the benchmark](https://github.com/Fidel2197/DataDock/blob/main/docs/performance.md)

### [FaultLab](https://fidel-portfolio-eta.vercel.app/faultlab.html) · Senior capstone

<sub>Python · Docker · Linux</sub>

We stopped a server for four seconds in one demo. **22 of 40 requests failed** the first time and **13** failed on the replay.

I built the dashboard and the Python controller. One thing I learned was to log when Docker actually stopped the service. The scheduled time alone couldn’t tell us which requests were affected.

In our formal tests, all 64 fault executions met the duration and cleanup requirements.

[Compare the two runs](https://fidel-portfolio-eta.vercel.app/faultlab.html#fl-demo)

## Inside the code

- **[SnapChef](https://snapchef-nine.vercel.app/)** turns a food photo into recipe ideas. [This test](https://github.com/Fidel2197/snapchef/blob/main/src/components/snapchef/use-account-history.test.tsx) checks what happens if you sign out while your saved recipes are still loading.
- **[SignalDesk](https://signaldesk-pink-two.vercel.app/)** lets you practice responding to incidents. [These tests](https://github.com/Fidel2197/SignalDesk/blob/main/tests/public-signals.test.ts) check that a status page timing out won’t make a service look healthy.
- **[Cowboy Bookstore](https://cowboy-online-bookstore.vercel.app/)** was a team project. [My merged pull request](https://github.com/CowboysBookstore/bookstore/pull/1) covers the cart, wishlist, checkout and order confirmation.

<details>
<summary>More from McNeese</summary>

I tested robotics prototypes in the lab and helped demonstrate them at Engineering Week. My team took first place in the 2023 VEX Robotics Competition. I also supported 50+ residents as an RA and served as Finance Zone Chair for our NSBE chapter, Treasurer for ACSA and Secretary for the Robotics Club.

For a [machine learning project](https://fidel-portfolio-eta.vercel.app/skills.html#machine-learning), I trained a PyTorch model on 17,880 job postings. It caught 90.75% of the fraudulent postings in the evaluation.

[Teaching, research and leadership](https://fidel-portfolio-eta.vercel.app/experience.html) · [TestOut Linux Pro certificate](./assets/testout-linux-pro.pdf)

</details>

I still make games, too. In [Arcane Duel](https://arcane-duel-sable.vercel.app/), you draw spells with your mouse or finger.
