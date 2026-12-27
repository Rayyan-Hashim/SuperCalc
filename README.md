<div align="center">

# SuperCalculator

### The next-generation AI scientific calculator that fits in your pocket

**Type a number. Watch maths come alive in 3D.**

<img src="docs/screenshots/home.png" alt="SuperCalculator home screen" width="300">

<br><br>

</div>

## Create and run the Streamlit app

### Run locally

**Requirements:** Python 3.12 (recommended), Git, and a browser.

```bash
git clone https://github.com/Rayyan-Hashim/SuperCalc.git
cd SuperCalc
python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m streamlit run app.py
```

On Windows PowerShell, activate the virtual environment with `.venv\Scripts\Activate.ps1`. Streamlit opens the app at <http://localhost:8501>.

### Deploy to Streamlit Community Cloud

1. Push this repository to GitHub.
2. Open [share.streamlit.io](https://share.streamlit.io/) and sign in.
3. Choose **Create app**.
4. Select the GitHub repository, branch (usually `main`), and set **Main file path** to `app.py`.
5. Use Python 3.12 if the app configuration offers a Python version.
6. Deploy. Streamlit Cloud installs [requirements.txt](requirements.txt) automatically.

No API keys or environment variables are required. After deployment, your app will have a Streamlit URL that you can open on a phone or add to the home screen.

> **Tips for the best experience**
> - Hold your phone **upright (portrait)**; the calculator is designed for it.
> - You need an **internet connection**, because the maths runs in the cloud.
> - If the app has been idle for a while it may take a few seconds to wake up. If you see a "wake up" button, tap it and wait.
> - Light or dark phone mode both work; SuperCalculator always uses its own black theme.

---

## Your calculator just levelled up

Most school calculators show you a number, and that's it. **SuperCalculator** shows you *why*.

It looks and feels like the classic calculator you already know, with chunky keys and a big `=` button. Its screen is a glowing holographic display, though, and it can draw **colourful 3D worlds** right where the digits used to be. Spin them with your finger, zoom in, change a number and watch the whole shape transform.

It was designed and built with the help of **AI coding agents**, and it's made for **high-school students** like you.

## See it in action

<table>
  <tr>
    <td align="center"><img src="docs/screenshots/3d-peaks.png" alt="Peaks 3D surface" width="240"><br><b>Peaks</b><br>mountains made of maths</td>
    <td align="center"><img src="docs/screenshots/3d-torus.png" alt="Torus" width="240"><br><b>Torus</b><br>a perfect 3D doughnut</td>
    <td align="center"><img src="docs/screenshots/3d-ripple.png" alt="Ripple surface" width="240"><br><b>Ripple</b><br>a drop hitting water</td>
  </tr>
  <tr>
    <td align="center"><img src="docs/screenshots/3d-saddle.png" alt="Saddle surface" width="240"><br><b>Saddle</b><br>the famous Pringle shape</td>
    <td align="center"><img src="docs/screenshots/3d-surf.png" alt="Trigonometric surface" width="240"><br><b>Trig surface</b><br>sin × cos in 3D</td>
    <td align="center"><img src="docs/screenshots/3d-proj3d.png" alt="3D projectile" width="240"><br><b>3D projectile</b><br>fly a ball through space</td>
  </tr>
</table>

## Why you'll love it

- **It's a real calculator.** sin, cos, tan, logs, roots, powers, π, `Ans`, and degrees or radians. Everything you need for class.
- **It shows the answer, not just the number.** Solve a quadratic and see the curve. Launch a projectile and see its flight path, with range and height.
- **3D at your fingertips.** Twelve stunning 3D and graph keys. Drag to rotate, pinch to zoom.
- **Just tap and type.** Open a function, type your numbers on the keypad and press `=`. No forms, no menus, no fuss.
- **Your phone, your calculator.** Made for mobile, and readable in light or dark mode.
- **Free and private.** No sign-up, no adverts, nothing stored about you.

## Three superpowers, one keypad

<table>
  <tr>
    <td align="center" width="33%"><h3>Math</h3>Quadratics, straight lines, simultaneous equations, trig, triangles, integrals, tangents, averages and best-fit lines</td>
    <td align="center" width="33%"><h3>Physics</h3>Projectile motion, equations of motion (SUVAT) and Ohm's law, each with a live graph</td>
    <td align="center" width="33%"><h3>3D</h3>Peaks, torus, ripple, saddle, sphere, cone, cylinder, paraboloid, Gaussian and a 3D projectile</td>
  </tr>
</table>

<div align="center">
<img src="docs/screenshots/physics-projectile.png" alt="Projectile motion with live graph" width="280">
&nbsp;&nbsp;
<img src="docs/screenshots/function-keys.png" alt="Neon function keys" width="280">
</div>

## Try this in your first five minutes

1. **Warm up:** type `sin(30)` and press `=`. You should get **0.5**.
2. **Throw a ball:** tap **Physics**, then **Proj**. Type `30`, press `=`, then type `45` and press `=`. How far does it fly? Now try `60`°. Does it go further or higher?
3. **Shape shifter:** tap **3D**, then **Ripple**. Type `2` and press `=`. Watch the waves grow. Spin it with your finger.
4. **Challenge a friend:** which launch angle gives the longest range? Use SuperCalculator to prove it.

## Make it your own

SuperCalculator is open for students to **remix with AI**. Want a new 3D shape, a colour theme or your favourite physics formula? Ask an AI coding agent to build it for you:

- **[EXTENDING.md](EXTENDING.md):** copy-and-paste prompts for your coding agent, made for students.
- **[SKILLS.md](SKILLS.md):** the full technical guide for AI coding agents and developers, including how to run and deploy your own copy.
- **[SuperCalculator — STEM tutoring laboratory](docs/SuperCalculator_STEM_Tutoring_Lab.ipynb):** a self-contained Jupyter notebook that teaches the maths and physics behind the calculator. Run it in Google Colab, no installation needed.

---

<div align="center">

**SuperCalculator** · Math · Physics · 3D · Built with Python and Streamlit for high-school STEM

<sub>A learning tool that uses simplified school models. Always check your units and assumptions.</sub>

</div>
