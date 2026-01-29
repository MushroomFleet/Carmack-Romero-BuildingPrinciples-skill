# Car-Mero Building Principles - Installation Guide

## 📦 What You Have

**File:** `carmero-building-principles.skill` (44.6 KB)

This is a distributable skill package containing all 10 files needed for the Car-Mero Building Principles skill:
- SKILL.md (main skill definition)
- README.md (skill documentation)
- 7 reference documents (design philosophy, technical principles, level design, implementation, assessment protocol, output template, research report)
- 1 template (README_CR assessment output template)

## 🚀 Installation Methods

### Method 1: Claude Desktop App (Recommended)

1. **Extract the .skill file:**
   ```bash
   unzip carmero-building-principles.skill
   ```

2. **Copy to your Claude skills directory:**
   ```bash
   # On macOS/Linux:
   cp -r carmero-building-principles ~/.claude/skills/user/
   
   # On Windows:
   xcopy carmero-building-principles %USERPROFILE%\.claude\skills\user\ /E /I
   ```

3. **Restart Claude** (if running)

4. **Test the skill:**
   - Open Claude
   - Type: "using Car-Mero Building Principles"
   - The skill should activate

### Method 2: Manual Installation

1. **Extract the .skill file** to get the `carmero-building-principles` folder

2. **Navigate to Claude's skills directory:**
   - macOS: `~/.claude/skills/user/`
   - Linux: `~/.claude/skills/user/`
   - Windows: `%USERPROFILE%\.claude\skills\user\`

3. **Place the extracted folder** into the `user` directory

4. **Verify structure:**
   ```
   skills/user/carmero-building-principles/
   ├── SKILL.md
   ├── README.md
   ├── assets/
   └── references/
   ```

### Method 3: Claude.ai Web Interface

1. **Extract the .skill file** locally

2. **In Claude.ai:**
   - Go to Settings → Skills
   - Click "Add Skill"
   - Upload the extracted folder or individual files

3. **Verify activation** by typing trigger phrase

## ✅ Verification

After installation, verify the skill works:

1. Start a new conversation with Claude
2. Type: `"using Car-Mero Building Principles"`
3. Provide a sample FPS game design snippet
4. Claude should read the skill files and begin assessment

### Expected Behavior

Claude will:
- Read SKILL.md to understand the workflow
- Reference the 7 documentation files in `/references/`
- Score your design across 10 dimensions
- Generate a README_CR.md assessment report

## 🎯 Activation Phrases

The skill responds to any of these triggers:
- "using Car-Mero Building Principles"
- "using Carmack-Romero principles"
- "CarmeroBuildingPrinciples"
- "using CarmeroBuildingPrinciples.skill"

## 📚 What Documents to Submit

The skill can assess:
- **Game Design Documents (GDDs)** - Overall FPS game plans
- **Level Design Specifications** - Map layouts and flow
- **Mechanics Specifications** - Combat and movement systems
- **Technical Specifications** - Performance and architecture
- **Weapon Design Documents** - Arsenal balance
- **Complete Game Plans** - Comprehensive development proposals

## 🔧 Troubleshooting

### Skill Not Activating

1. **Check file structure:**
   ```bash
   ls -la ~/.claude/skills/user/carmero-building-principles/
   ```
   Should show SKILL.md, README.md, assets/, and references/

2. **Verify SKILL.md exists:**
   ```bash
   cat ~/.claude/skills/user/carmero-building-principles/SKILL.md | head -5
   ```
   Should show the skill metadata (name, description)

3. **Restart Claude completely**

4. **Check Claude logs** for any skill loading errors

### Skill Loads But Doesn't Work

1. **Verify all reference files exist:**
   ```bash
   ls ~/.claude/skills/user/carmero-building-principles/references/
   ```
   Should show 7 .md files

2. **Check file permissions:**
   ```bash
   chmod -R 644 ~/.claude/skills/user/carmero-building-principles/*
   chmod 755 ~/.claude/skills/user/carmero-building-principles/
   ```

3. **Try explicit activation:** "Read the CarmeroBuildingPrinciples.skill and assess my FPS design"

## 📖 Usage Example

```
You: "I have an FPS game design. Can you assess it using Car-Mero Building Principles?"

Claude: [Activates skill, reads SKILL.md and references]

You: [Paste or describe your FPS game design]

Claude: [Performs comprehensive assessment across 10 dimensions, 
         generates README_CR.md with scores, gap analysis, and recommendations]
```

## 🌟 What to Expect

The skill will generate a comprehensive assessment including:

1. **Executive Summary** - Overall score and key findings
2. **Dimension Scores** - All 10 dimensions rated 1-5
3. **Tier Analysis** - Weighted averages by tier (Core Gameplay 3x, Technical 2x, Level Design 2x, Process 1x)
4. **Critical Gaps** - Detailed analysis of dimensions < 3
5. **Enhancement Recommendations** - Prioritized, actionable improvements
6. **Enhanced Plan** - Rewritten design incorporating recommendations
7. **Implementation Roadmap** - Quick wins → Medium-term → Long-term

## 🎮 The 10 Dimensions

Your FPS design will be assessed on:

### Tier 1: Core Gameplay (3x weight)
1. Speed-And-Flow
2. Fun-First
3. Weapon-Balance

### Tier 2: Technical Excellence (2x weight)
4. 60fps-Locked
5. Latency-First
6. Simplicity-Over-Cleverness

### Tier 3: Level Design (2x weight)
7. Level-Horseshoe
8. Contrast-Everywhere
9. Secrets-Integral

### Tier 4: Process (1x weight)
10. Polish-As-You-Go

## 📋 File Manifest

The .skill file contains:

```
carmero-building-principles/
├── SKILL.md (9.7 KB)                                    # Main skill definition
├── README.md (7.9 KB)                                   # Skill documentation
├── assets/
│   └── README_CR_template.md (3.6 KB)                   # Output template
└── references/
    ├── assessment-protocol.md (12.2 KB)                 # Scoring rubrics
    ├── carmack-romero-research-report.md (14.2 KB)     # Research corpus ⭐
    ├── design-philosophy.md (8.7 KB)                    # Core methodology
    ├── implementation-principles.md (12.1 KB)           # id Software process
    ├── level-design-principles.md (12.3 KB)             # Romero's 8 rules
    ├── output-template.md (12.4 KB)                     # README_CR format
    └── technical-principles.md (10.7 KB)                # Carmack's philosophy
```

**Total:** 10 files, 106 KB uncompressed, 44.6 KB compressed

## 🔗 Additional Resources

- **GitHub Repository:** https://github.com/MushroomFleet/Carmack-Romero-BuildingPrinciples-skill
- **Research Foundation:** `references/carmack-romero-research-report.md` (included in skill)
- **Original Games:** Wolfenstein 3D (1992), Doom (1993), Quake (1996)

## 💡 Pro Tips

1. **Read the grounding document first:** `references/carmack-romero-research-report.md` contains all the research
2. **Start with small designs:** Test the skill on a single weapon or level before full GDDs
3. **Compare to id Software games:** Have Doom/Quake in mind when reviewing assessments
4. **Focus on Tier 1 first:** Core gameplay (Speed, Fun, Weapons) must be right before anything else
5. **Use the enhanced plans:** The skill rewrites your design with improvements—use it!

## 📝 Citation

When using this skill in your research or project:

```bibtex
@software{carmero_building_principles,
  title = {Car-Mero Building Principles: FPS Game Design Assessment Framework},
  author = {Drift Johnson},
  year = {2025},
  url = {https://github.com/MushroomFleet/Carmack-Romero-BuildingPrinciples-skill},
  version = {1.0.0}
}
```

## 🎯 Success Criteria

You'll know the skill is working when:
- ✅ Claude reads SKILL.md automatically
- ✅ Claude references Carmack/Romero quotes from research
- ✅ You receive scores for all 10 dimensions
- ✅ README_CR.md is generated with specific recommendations
- ✅ Recommendations cite id Software practices

---

**Ready to assess your FPS design the id Software way!**

*"If it's not fun, it's not done." - John Romero*
