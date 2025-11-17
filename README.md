# Claude Code Demo

A technical presentation about **Conversational Development with Claude Code**.

## About This Talk

This presentation shares practical experience using Claude Code for software development, demonstrating how conversational AI transforms the development workflow.

### Topics Covered

- Claude Code core features and productivity benefits
- End-to-end conversational development workflow
- Effective prompt engineering with claude.md
- Backend vs Frontend development strategies
- Automated test data generation (38 test files case study)
- AI-assisted vs traditional development efficiency comparison
- Development tools comparison (Claude Code vs Gemini CLI vs Claude Desktop)

## Real-World Case Study

The presentation features a real-world implementation case: **batch shipping functionality for a crowdfunding platform**.

**Key Highlights:**
- Business requirement: Bulk processing of shipping information for crowdfunding orders
- Scope: CSV upload processing, validation, error handling
- Scale: Supporting up to 2,000 orders per batch with 12+ logistics providers

## Files

- `slides.md` - Presentation source in Marp format
- `slides.html` - Browser-ready HTML presentation
- `slides.pdf` - PDF version for sharing and printing
- `plan1.png`, `plan2.png` - Development workflow diagrams

## Usage

### View Online
Open `slides.html` in your browser to view the presentation.

### Edit Slides
Install [Marp CLI](https://github.com/marp-team/marp-cli):

```bash
npm install -g @marp-team/marp-cli
```

Regenerate after editing `slides.md`:

```bash
# Generate HTML
marp slides.md -o slides.html

# Generate PDF
marp slides.md --pdf --allow-local-files
```

## Language

Presentation content is in Traditional Chinese (繁體中文).

## License

For technical exchange and learning purposes.
