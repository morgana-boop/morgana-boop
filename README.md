<img width="100%" src="./assets/badges.svg" alt="mode: hunting | bugs found: 2 | reports fixed: 2 | scope: web security"/>

```diff
@@./hunt.sh @@
- [FOUND] m███████████.com.br ..... Session Not Invalidated on Logout .. [OPEN]
- [FOUND] m███████████.com.br ..... BOLA in API ........................ [OPEN]
- [FOUND] m███████████.com.br ..... IDOR acess control ................. [OPEN]
+ [FOUND] i███████████.com.br ..... Stored HTML Injection .............. [FIXED]
+ [FOUND] i███████████.com.br ..... No Rate Limiting (enrol key) ....... [FIXED]
```

### About
Computer Science student at **IFMA**, focused on systems, networking and security. Arch Linux is my daily driver and lab.

- **C**: fundamentals, algorithms, data structures
- **Python / Node.js**: automation and small APIs
- **Linux / Bash**: administration and automation
- **Security**: web security, log analysis, detection

### Stack
![Stack](https://skillicons.dev/icons?i=arch,c,python,bash,git,js,sqlite&perline=7)

### Projects
| Project | Description |
|---|---|
| [Mini SOC Lab](https://github.com/morgana-boop/mini-soc-lab) | Log collection, attack simulation, detection and incident investigation |
| [Uptime Monitor](https://github.com/morgana-boop/uptime-monitor) | Daily URL checks via Python + GitHub Actions |
| [Notes API](https://github.com/morgana-boop/notes-api) | REST CRUD API: Node.js, Express, SQLite |
| [QAScript](https://github.com/morgana-boop/QAScript) | Automated tests for rule H4 (discount and shipping): Ipê Pedidos |


### Discovered Issues
| Issue | Description | Status |
|---|---|---|
| [#86](https://github.com/Forte-Tecnologias/portal-cursos-feedback/issues/86) | Persistent HTML injection in submission comments: external `src` attributes are auto-requested by viewers' browsers, leaking IP/User-Agent | Fixed |
| [#85](https://github.com/Forte-Tecnologias/portal-cursos-feedback/issues/85) | No rate limiting on course enrolment key validation | Fixed |



### GitHub Stats

<p align="center">
  <img height="165" src="https://github-readme-stats.anuraghazra1.vercel.app/api?username=morgana-boop&show_icons=true&theme=tokyonight&hide_border=true&include_all_commits=true" alt="GitHub Stats"/>
  <img height="165" src="https://streak-stats.demolab.com?user=morgana-boop&theme=tokyonight&hide_border=true" alt="GitHub Streak"/>
</p>
