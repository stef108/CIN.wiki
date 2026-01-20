#GitHub Branching Model (Git Flow)

```
* eb379e9 (HEAD -> develop, origin/develop) enforcing sonarcloud quality gate
| *   9148dca (tag: v1.0.3, origin/main, origin/HEAD) Merge pull request #37 from stef108/feature/login-update
| |\
| | * 65d4720 (origin/feature/login-update, feature/login-update) removed logging userdata from login test function. added alot more tests
| |/
|/|
| *   421cce1 (tag: v1.0.2) Merge pull request #36 from stef108/develop
| |\
| |/
|/|
* | 89f5810 indentation causing workflow.yaml to fail
* | 068a756  missing name value in dev
* | c2ed620 emergency fix for verifycheck on develop
* |   a539094 Merge pull request #35 from stef108/feature/verify-smokecheck
|\ \
| * | 5c4fb24 (origin/feature/verify-smokecheck, feature/verify-smokecheck) added smokecheck to verify production is ready after pushing to main
|/ /
* | 49fa199 Merge pull request #33 from stef108/main
|\|
| *   4b794a1 (tag: v1.0.1, main, feature/dyn-variables) Merge pull request #32 from stef108/develop
| |\
| |/
|/|
* | 836645a expanded readme uml to showcase our deployment
| *   3911dc0 (tag: v1.0.0) Release v1.0.0: MVP Launch
| |\
| |/
|/|
* |   cb2d786 Merge pull request #30 from stef108/feature/issue-7-login
|\ \
| * | af2cbe3 (origin/feature/issue-7-login) feat: implement loginlogic (closes #7)
* | |   b3c1b92 Merge pull request #29 from stef108/feature/8-dashboard
|\ \ \
| |/ /
|/| |
| * | 2894229 (feature/8-dashboard) feat: add dashboard (closes #8)
* | |   ba588e0 Merge pull request #28 from stef108/main
|\ \ \
| |/ /
|/| /
| |/
```
```
main (productie) ──●────────●────────●──→ alleen releases
                    ↑        ↑        ↑
                    │        │        │
develop ──●──●──●──●──●──●──●──●──●──●──→ integratie branch
          ↑  ↑  ↑     ↑  ↑  ↑
          │  │  │     │  │  │
feature/A ●──●──┘     │  │  │
feature/B    ●────●───┘  │  │
feature/C       ●────●───┘  │
hotfix          ●───────────┘
```
### Hoe het werkt:

Je werkt in een feature branch (feature/login)
Als klaar → merge naar develop (test-omgeving)
Alles werkt? → merge develop naar main (productie)
main krijgt een versie tag (v1.0.0)
Probleem: Je moet develop syncen met main na elke release

### Voordelen:

✓ Main is altijd stabiel
✓ Develop is voor testen
✓ Meerdere features tegelijk ontwikkelen

### Nadelen:

✗ Veel branches om te beheren
✗ Moet steeds syncen
✗ Ingewikkeld voor kleine teams


# De Simpele Versie (GitHub Flow)

```
main ──●────────●────────●────────●──→ altijd klaar voor productie
        ↑        ↑        ↑        ↑
        │        │        │        │
feature/A ●──●──┘│        │        │
feature/B   ●────●────●───┘        │
feature/C      ●───────────────●───┘
```

### Hoe het werkt:

Je werkt in een feature branch
Als klaar → direct naar main
Main wordt automatisch deployed

### Voordelen:

✓ Super simpel
✓ Geen sync problemen
✓ Sneller deployen

### Nadelen:

✗ Main moet altijd 100% getest zijn
✗ Minder controle over releases





