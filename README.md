# Joshua Muellenbach

I build computer vision tools for rail inspection and warehouse safety. At Gridlock Box LLC, I built software that turns phone scans into custom packaging designs.

I study computer science at Rose-Hulman and I'm applying for **Summer 2027 AI and data science internships**.

[Portfolio](https://joshuamuellenbach.com) · [Resume](https://joshuamuellenbach.com/resume) · [Contact](https://joshuamuellenbach.com/contact)

## Applied AI

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/joshuamuellenbach25/RailReady">RailReady</a></h3>
      <a href="https://github.com/joshuamuellenbach25/RailReady#demo"><img src="https://raw.githubusercontent.com/joshuamuellenbach25/joshuamuellenbach25/main/media/railready.jpg" width="100%" alt="RailReady marks a rail joint and a damaged tie for review"></a>
      <p>A rail crew can record photos and voice notes offline. Office staff check the model's findings before pricing a repair.</p>
      <p>I built RailReady at VibeCon and kept building it: offline photo and voice capture, AI photo findings, map-based inspections, work orders, invoices and handoff checklists.</p>
      <a href="https://github.com/joshuamuellenbach25/RailReady#demo">Watch the demo</a> · <a href="https://github.com/joshuamuellenbach25/RailReady#image-evaluation">Image evaluation</a>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/joshuamuellenbach25/Vast-Builders-Challenge-Andon-Factory-Workflow">Scribner</a></h3>
      <a href="https://github.com/joshuamuellenbach25/Vast-Builders-Challenge-Andon-Factory-Workflow#screenshots"><img src="https://raw.githubusercontent.com/joshuamuellenbach25/joshuamuellenbach25/main/media/scribner.jpg" width="100%" alt="Scribner's local demo shows a warehouse clip and an operator review queue"></a>
      <p>When someone comes close to a moving vehicle, Scribner flags the clip for review using NVIDIA Cosmos captions and YOLO11 detections.</p>
      <p>I deployed Scribner to the event's Kubernetes cluster on live VAST video, and built its video search API routes, operator controls, footage re-ingest pipeline and tests.</p>
      <a href="https://github.com/0-Scribner/Vast-Builders-Challenge-Andon-Factory-Workflow/commit/57df441f75a9647ba9fb43882fd501db2b57a7e8">API changes</a> · <a href="https://github.com/0-Scribner/Vast-Builders-Challenge-Andon-Factory-Workflow/commit/e6dcce8c4da33ae9cbb6586a8b0e31626c4cd11c">Dashboard changes</a>
    </td>
  </tr>
</table>

### [My AI development environment](https://joshuamuellenbach.com/projects/ai-development-environment)

I wanted coding agents to stop repeating mistakes across sessions. I designed a system that gives them the relevant decisions and past failures. Closing an issue requires a passing check and my confirmation. The case study walks through what happens when either is missing.

### [Context-aware autocomplete for Claude Code](https://joshuamuellenbach.com/projects/context-aware-autocomplete)

It suggests folders, repositories and memory notes from my knowledge graph as I type, then inserts the pick with one keystroke. It cut false suggestions from 4,451 to 2,056 across 7,166 test keystrokes, with no loss in top-three accuracy.

## Systems engineering

- **[Change Impact Engine](https://github.com/joshuamuellenbach25/change-impact-engine)** shows which drawings, work instructions, inspections and approvals a part revision affects, with the evidence path behind every answer. On 600 real Flutter commits, its update algorithm averaged 3.98 times the speed of standard incremental updates. [Project page](https://joshuamuellenbach.com/projects/change-impact-engine)
- **[Blast Radius](https://github.com/joshuamuellenbach25/Blast-Radius)** selects tests for each SQLGlot patch. Its best score on the practice board was 215.6 seconds against a 1,614.1-second baseline, with zero missed failing tests.
- **[Shopping Sessions](https://github.com/joshuamuellenbach25/Shopping-Sessions)** converts messy CSVs into two Parquet tables in Rust. It processed the practice board's hidden event set in 0.85 seconds.
- **[Midwest Quantum](https://github.com/joshuamuellenbach25/Midwest-Quantum)** uses exact statevector simulation to find the highest-probability output of circuits up to 28 qubits.
