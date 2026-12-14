<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img src="assets/header-light.svg" width="100%" alt="Ali, Backend and Infrastructure Engineer. A terminal replays a fault-injection run from rabbitmq-eval: when the node holding the queue is killed, the quorum queue is back in 4.7 s, the classic queue in 32.3 s, and no confirmed message is lost.">
</picture>

Backend and infrastructure engineer working mainly in **Python** and **Go**. I build APIs and the systems they run on (message queues, databases, containers, CI/CD, monitoring) and test how they behave under load and failure.

M.Sc. student in Software Engineering; seminar research on SLO-driven autoscaling and resilience in cloud-native microservices.

### Selected work

<table>
  <tr>
    <td colspan="2" valign="top">
      <h3><a href="https://github.com/nickravesh/rabbitmq-eval">rabbitmq-eval</a></h3>
      A reproducible benchmark of RabbitMQ under load and under failure: broker crashes, node loss, consumer crashes and disk alarms, on one node and on a 3-node cluster, with classic and quorum queues. Every run is scripted from a spec and every number is traced back to its raw data.
      <br><br>
      <b>11</b> experiments&ensp;·&ensp;<b>60 / 60</b> valid runs&ensp;·&ensp;<b>5</b> fault scenarios&ensp;·&ensp;<b>0</b> confirmed messages lost
      <br><br>
      <samp>Python · RabbitMQ · Docker Compose · PerfTest · Prometheus</samp>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/nickravesh/StarVault">StarVault</a></h3>
      A desktop app that keeps a local, up-to-date git copy of every repository you've starred, including ones later removed from GitHub. Full history up to 1 GB per repo, a guaranteed free-disk reserve, and downloads that are safe to interrupt.
      <br><br>
      <samp>Go · Wails · SQLite FTS5</samp>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/nickravesh/TwoTab">TwoTab</a></h3>
      A privacy-first tab manager for Chromium browsers. Saves open tabs into searchable collections and frees their memory. No accounts, servers or telemetry; tab data never leaves the browser.
      <br><br>
      <b>1,044</b> tests&ensp;·&ensp;Manifest V3&ensp;·&ensp;on-device AI features
      <br><br>
      <samp>TypeScript · React · WXT · Playwright</samp>
    </td>
  </tr>
</table>

### Stack

<table>
  <tr><td><b>Languages</b></td><td><kbd>Python</kbd> <kbd>Go</kbd> <kbd>TypeScript</kbd> <kbd>Bash</kbd></td></tr>
  <tr><td><b>Backend</b></td><td><kbd>Django</kbd> <kbd>Django REST Framework</kbd> <kbd>Celery</kbd> <kbd>WebSockets</kbd></td></tr>
  <tr><td><b>Data &amp; messaging</b></td><td><kbd>PostgreSQL</kbd> <kbd>Redis</kbd> <kbd>RabbitMQ</kbd> <kbd>SQLite</kbd></td></tr>
  <tr><td><b>Infrastructure</b></td><td><kbd>Linux</kbd> <kbd>Docker</kbd> <kbd>Docker Compose</kbd> <kbd>Nginx</kbd> <kbd>Cloudflare</kbd></td></tr>
  <tr><td><b>Observability</b></td><td><kbd>Prometheus</kbd> <kbd>Grafana</kbd> <kbd>SLOs &amp; error budgets</kbd></td></tr>
  <tr><td><b>Delivery</b></td><td><kbd>GitHub Actions</kbd> <kbd>CI/CD</kbd></td></tr>
</table>
