# CourseAgent: Rapid Prototype Plan

> **Goal**: Build a working course creation prototype in 2-4 weeks to validate the concept

**Strategy**: Add education agents alongside existing research agents (don't replace)

---

## Why Rapid Prototype?

✅ Validate concept in weeks, not months
✅ No need to delete/replace existing code
✅ Low risk - doesn't break current functionality
✅ Fast feedback from real course generation
✅ Only ~1,100 lines of new code

---

## What You'll Get

**Input**: Course topic (e.g., "Python for Data Science")
**Output**: Complete course with:
- Course outline with learning objectives
- 5 modules with lesson content (markdown)
- **Slidev presentation slides** (markdown) for each module
- **Jupyter notebook exercises** with solutions for each module
- Organized directory structure

**Command**: `cmbagent create-course --topic "Python Basics"`

---

## Prototype Scope (MVP)

### Build (Included)
- ✅ 5 core agents: planner, lesson writer, exercise maker, **slide generator, notebook creator**
- ✅ Simple orchestration function
- ✅ Markdown output (lessons)
- ✅ **Slidev slides** (markdown format)
- ✅ **Jupyter notebooks** for exercises
- ✅ CLI command
- ✅ Basic testing
- ✅ 1 quality review agent
- ✅ Demo course generation
- ✅ **Reference examples** from your existing courses

### Skip for Now (Add Later)
- ❌ Formal assessments/quizzes
- ❌ Code validation (auto-running exercises)
- ❌ Advanced pedagogical review
- ❌ RAG agents for teaching methods
- ❌ Difficulty calibration
- ❌ Full UI updates

---

## Implementation Plan

### Phase 0: Setup (1 day)
- [ ] Create branch: `prototype/course-creation`
- [ ] **Collect example courses**: Gather your existing Slidev courses as reference
- [ ] **Create examples directory**: `cmbagent/examples/reference_courses/`
  - Add 2-3 of your best Slidev slide decks
  - Add 2-3 Jupyter notebook examples
- [ ] Research: Review collected examples for patterns
- [ ] Set up test course topic: "Python Basics" (5 modules)

### Phase 1: Core Agents (Week 1)

**Day 1-2: Course Planner Agent**
- [ ] Create: `cmbagent/agents/course_planner.py`
- [ ] Create: `cmbagent/agents/course_planner.yaml`

```yaml
# course_planner.yaml
description: "Creates course outline with modules and learning objectives"
instructions: |
  Given a course topic and target audience, create a structured course outline:
  1. Define 5 modules with clear progression
  2. Write learning objectives for each module (use action verbs)
  3. Ensure prerequisites flow logically (module N uses concepts from module N-1)
  4. Output as structured format (JSON or markdown)
```

- [ ] Test: Generate outline for "Python Basics for Beginners"

**Day 3-4: Lesson Writer Agent**
- [ ] Create: `cmbagent/agents/lesson_writer.py`
- [ ] Create: `cmbagent/agents/lesson_writer.yaml`

```yaml
# lesson_writer.yaml
description: "Writes clear lesson content explaining concepts"
instructions: |
  Given a learning objective, write lesson content:
  1. Start with motivation (why this matters)
  2. Explain concept clearly with concrete examples
  3. Build from simple to complex
  4. Include code examples (if applicable)
  5. Highlight common mistakes
  6. Output as markdown
```

- [ ] Test: Generate lesson for "Variables and Data Types"

**Day 5-6: Slide Generator Agent (Slidev)**
- [ ] Create: `cmbagent/agents/slide_generator.py`
- [ ] Create: `cmbagent/agents/slide_generator.yaml`

```yaml
# slide_generator.yaml
description: "Generates Slidev presentation slides in markdown format"
instructions: |
  Given a lesson topic and content, create Slidev slides:
  1. Use Slidev markdown format with --- separators
  2. Start with title slide
  3. One concept per slide (keep text minimal)
  4. Include code examples in proper syntax highlighting
  5. Use Slidev features: v-click, layout options
  6. Add speaker notes with <!--  -->
  7. Reference the example slides in cmbagent/examples/reference_courses/

  Example structure:
  ---
  # Module Title
  Subtitle or key question
  ---
  ## Concept Name
  - Key point 1 <v-click>
  - Key point 2 </v-click>
  ---
  ## Code Example
  ```python
  # Clear, commented code
  ```
```

- [ ] Test: Generate Slidev slides for "Variables and Data Types"
- [ ] Verify: Open in Slidev to check formatting

**Day 7-8: Notebook Exercise Creator Agent**
- [ ] Create: `cmbagent/agents/notebook_exercise_creator.py`
- [ ] Create: `cmbagent/agents/notebook_exercise_creator.yaml`

```yaml
# notebook_exercise_creator.yaml
description: "Creates Jupyter notebook exercises with interactive cells"
instructions: |
  Given a lesson topic, create a Jupyter notebook with:
  1. Title and learning objectives (markdown cell)
  2. Brief concept review (markdown)
  3. 5-7 exercises with progressive difficulty:
     - Markdown cell: Exercise description
     - Code cell: Starter code (with TODO comments)
     - Code cell (collapsed): Solution
  4. Include test cells to verify solutions
  5. Add hints as markdown cells
  6. Reference the example notebooks in cmbagent/examples/reference_courses/

  Notebook structure:
  - Use nbformat to generate .ipynb files
  - Add cell metadata for hiding solutions
  - Include imports at the top
  - Add "Run this cell to check your answer" cells
```

- [ ] Test: Generate notebook for "Variables and Data Types"
- [ ] Verify: Open in Jupyter to check structure

**Day 9: Exercise Maker Agent (Markdown - Optional)**
- [ ] Create: `cmbagent/agents/exercise_maker.py`
- [ ] Create: `cmbagent/agents/exercise_maker.yaml`
- [ ] Note: This is now optional since notebooks are primary exercise format
- [ ] Could generate markdown exercises for non-coding topics

**Estimated**: ~1,000 lines (5 agents × 200 lines each)

### Phase 2: Integration (Week 2, Days 10-13)

**Day 10-11: Orchestration Function**
- [ ] Add to `cmbagent/cmbagent.py`:

```python
def create_course(
    topic: str,
    num_modules: int = 5,
    target_audience: str = "beginners",
    model: str = 'gpt-4o',
    work_dir: str = None,
    include_slides: bool = True,
    include_notebooks: bool = True
) -> str:
    """
    Create a complete course with lessons, slides, and notebook exercises.

    Args:
        topic: Course topic (e.g., "Python Programming Basics")
        num_modules: Number of modules to create
        target_audience: Beginner, intermediate, or advanced
        model: LLM model to use
        work_dir: Output directory
        include_slides: Generate Slidev slides
        include_notebooks: Generate Jupyter notebook exercises

    Returns:
        Path to generated course
    """
    # 1. Initialize context
    shared_context = {
        'course_topic': topic,
        'target_audience': target_audience,
        'num_modules': num_modules,
        'reference_examples': load_reference_examples()
    }

    # 2. course_planner: Create outline
    planner = CoursePlannerAgent(llm_config=...)
    outline = planner.generate_outline(topic, num_modules)
    shared_context['course_outline'] = outline

    # 3. For each module:
    for module in outline['modules']:
        # lesson_writer: Write lesson content (markdown)
        writer = LessonWriterAgent(llm_config=...)
        lesson = writer.write_lesson(module['objective'], shared_context)

        # slide_generator: Create Slidev slides
        if include_slides:
            slide_gen = SlideGeneratorAgent(llm_config=...)
            slides = slide_gen.generate_slides(
                module['objective'],
                lesson,
                shared_context
            )

        # notebook_exercise_creator: Create Jupyter notebooks
        if include_notebooks:
            nb_creator = NotebookExerciseCreatorAgent(llm_config=...)
            notebook = nb_creator.create_notebook(
                module['topic'],
                lesson,
                shared_context
            )

        # Save to directory
        save_module(
            module,
            lesson,
            slides if include_slides else None,
            notebook if include_notebooks else None,
            work_dir
        )

    return work_dir

def load_reference_examples():
    """Load example courses to use as reference"""
    examples_dir = "cmbagent/examples/reference_courses/"
    return {
        'slides': load_slidev_examples(examples_dir),
        'notebooks': load_notebook_examples(examples_dir)
    }
```

- [ ] Test: End-to-end course creation with simple 2-module course

**Day 12: CLI Command**
- [ ] Add to `cmbagent/cli.py`:

```python
@click.command()
@click.option('--topic', required=True, help='Course topic')
@click.option('--modules', default=5, help='Number of modules')
@click.option('--audience', default='beginners', help='Target audience')
@click.option('--no-slides', is_flag=True, help='Skip slide generation')
@click.option('--no-notebooks', is_flag=True, help='Skip notebook generation')
def create_course(topic, modules, audience, no_slides, no_notebooks):
    """Create a complete course with lessons, slides, and notebook exercises"""
    import cmbagent
    output_path = cmbagent.create_course(
        topic=topic,
        num_modules=modules,
        target_audience=audience,
        include_slides=not no_slides,
        include_notebooks=not no_notebooks
    )
    click.echo(f"Course created at: {output_path}")
    click.echo(f"  - Lessons: ✓")
    if not no_slides:
        click.echo(f"  - Slidev slides: ✓")
    if not no_notebooks:
        click.echo(f"  - Jupyter notebooks: ✓")
```

- [ ] Test: `cmbagent create-course --topic "Python Basics" --modules 3`

**Day 13: Context & Integration Testing**
- [ ] Ensure context flows between agents
- [ ] Ensure reference examples are loaded correctly
- [ ] Test error handling
- [ ] Verify output structure (slides + notebooks)
- [ ] Test Slidev slides render correctly
- [ ] Test Jupyter notebooks open and run

**Estimated**: ~150 lines

### Phase 3: Output & Testing (Week 2-3, Days 14-16)

**Day 14: Output Structure**
- [ ] Implement directory structure:

```python
def setup_course_directory(topic, work_dir):
    """Create organized output directory"""
    course_dir = os.path.join(work_dir, sanitize_filename(topic))
    os.makedirs(course_dir, exist_ok=True)

    # Structure:
    # course_dir/
    #   course_outline.md
    #   README.md (how to use the course)
    #   slides/               # Slidev presentations
    #     slides.md           # Combined or per-module
    #     module_1.md
    #     module_2.md
    #     ...
    #   notebooks/            # Jupyter exercises
    #     module_1_exercises.ipynb
    #     module_2_exercises.ipynb
    #     ...
    #   lessons/              # Detailed lesson content
    #     module_1.md
    #     module_2.md
    #     ...

    return course_dir

def save_module(module, lesson, slides, notebook, work_dir):
    """Save all module components"""
    # Save lesson
    with open(f"{work_dir}/lessons/{module['name']}.md", 'w') as f:
        f.write(lesson)

    # Save slides (Slidev format)
    if slides:
        with open(f"{work_dir}/slides/{module['name']}.md", 'w') as f:
            f.write(slides)

    # Save notebook (using nbformat)
    if notebook:
        import nbformat
        with open(f"{work_dir}/notebooks/{module['name']}_exercises.ipynb", 'w') as f:
            nbformat.write(notebook, f)
```

- [ ] Add `nbformat` to dependencies for notebook generation

**Day 15: Basic Tests**
- [ ] Create: `tests/test_course_creation.py`

```python
def test_course_planner():
    """Test course outline generation"""
    outline = create_outline("Python Basics", num_modules=3)
    assert len(outline['modules']) == 3
    assert all('objective' in m for m in outline['modules'])

def test_lesson_writer():
    """Test lesson generation"""
    lesson = write_lesson("Understand variables and data types")
    assert len(lesson) > 500  # Substantive content
    assert "example" in lesson.lower()

def test_slide_generator():
    """Test Slidev slide generation"""
    slides = generate_slides("Variables and Data Types", lesson_content)
    assert "---" in slides  # Slidev separator
    assert "```python" in slides  # Code blocks
    # Test it renders in Slidev

def test_notebook_creator():
    """Test Jupyter notebook generation"""
    import nbformat
    notebook = create_notebook("Variables and Data Types")
    assert notebook['nbformat'] == 4
    assert len(notebook['cells']) >= 5
    # Check for markdown and code cells
    cell_types = [cell['cell_type'] for cell in notebook['cells']]
    assert 'markdown' in cell_types
    assert 'code' in cell_types

def test_end_to_end():
    """Test complete course creation"""
    output = cmbagent.create_course(
        topic="Python Basics",
        num_modules=3,
        include_slides=True,
        include_notebooks=True
    )
    assert os.path.exists(output)
    assert os.path.exists(f"{output}/course_outline.md")
    assert os.path.exists(f"{output}/lessons/module_1.md")
    assert os.path.exists(f"{output}/slides/module_1.md")
    assert os.path.exists(f"{output}/notebooks/module_1_exercises.ipynb")

def test_reference_examples_loaded():
    """Test that reference examples are loaded"""
    examples = load_reference_examples()
    assert 'slides' in examples
    assert 'notebooks' in examples
    assert len(examples['slides']) > 0
```

**Day 16: Manual Testing & Validation**
- [ ] Generate: "Python Basics for Beginners" (5 modules)
- [ ] Generate: "Introduction to Git" (3 modules)
- [ ] **Validate Slidev slides**:
  - Open in Slidev: `cd slides && npx slidev module_1.md`
  - Check formatting, code highlighting, transitions
- [ ] **Validate Jupyter notebooks**:
  - Open in Jupyter Lab
  - Run all cells to verify no errors
  - Check exercise structure and solutions
- [ ] Review content quality manually
- [ ] Compare to your reference examples
- [ ] Document issues and improvements needed

**Estimated**: ~200 lines

### Phase 4: Polish & Demo (Week 3-4, Days 17-21)

**Day 17-18: Quality Review Agent**
- [ ] Create: `cmbagent/agents/content_reviewer.py`
- [ ] Create: `cmbagent/agents/content_reviewer.yaml`

```yaml
# content_reviewer.yaml
description: "Reviews lesson content for clarity and completeness"
instructions: |
  Review lesson content and provide feedback:
  1. Check if learning objectives are met
  2. Verify examples are clear and correct
  3. Ensure prerequisites are explained
  4. Check for common misconceptions
  5. Suggest improvements
```

- [ ] Integrate into `create_course()` workflow
- [ ] Test: Review generated lessons, slides, and notebooks

**Day 19: Minimal UI Update (Optional)**
- [ ] Add to existing Streamlit GUI: Dropdown for task type
- [ ] OR: Skip UI update for prototype (CLI is enough)

**Day 20: Create Demo Course**
- [ ] Generate complete "Python Programming Basics" (5 modules)
- [ ] Review all content: lessons, slides, notebooks
- [ ] Test slides in Slidev
- [ ] Test notebooks in Jupyter
- [ ] Polish any obvious issues
- [ ] Package as example

**Day 21: Documentation**
- [ ] Update README.md with course creation section:

```markdown
## Course Creation (Beta)

Create complete courses with lessons, Slidev slides, and Jupyter notebook exercises:

```bash
cmbagent create-course --topic "Python Basics" --modules 5
```

Output structure:
```
Python_Basics/
  course_outline.md
  README.md
  slides/
    module_1.md        # Slidev presentations
    module_2.md
    ...
  notebooks/
    module_1_exercises.ipynb  # Jupyter notebooks
    module_2_exercises.ipynb
    ...
  lessons/
    module_1.md        # Detailed lessons
    module_2.md
    ...
```

**Using the course:**
- Slides: `cd slides && npx slidev module_1.md`
- Notebooks: Open in Jupyter Lab
- Lessons: Read markdown files

**Reference examples:**
- Place your existing Slidev courses in `cmbagent/examples/reference_courses/`
- Agents will use them as style reference
```

- [ ] Document how to add reference courses

**Estimated**: ~250 lines

---

## Total Effort Summary

| Component | Lines | Time |
|-----------|-------|------|
| 5 core agents (planner, lesson, slides, notebooks, reviewer) | ~1,000 | 9 days |
| Orchestration + reference examples | ~150 | 4 days |
| Output structure (with nbformat) | ~100 | 1 day |
| Testing (including Slidev/Jupyter validation) | ~200 | 2 days |
| Quality agent | ~200 | 2 days |
| UI tweak (optional) | ~50 | 1 day |
| Documentation | ~100 | 2 days |
| **TOTAL** | **~1,800** | **21-23 days (3 weeks)** |

**Dependencies to add:**
- `nbformat` - Jupyter notebook generation
- `slidev` (npm) - For testing slides (not Python dependency)

---

## Suggested Test Course

**"Python Programming Fundamentals"** (5 modules)

1. **Module 1: Getting Started**
   - Variables, data types, basic operations
   - Print, input, simple calculations

2. **Module 2: Control Flow**
   - If/else statements
   - While and for loops
   - Break and continue

3. **Module 3: Functions**
   - Defining functions
   - Parameters and return values
   - Scope and namespaces

4. **Module 4: Data Structures**
   - Lists and list operations
   - Dictionaries and sets
   - Tuples and comprehensions

5. **Module 5: File I/O and Errors**
   - Reading and writing files
   - Exception handling
   - Working with CSV/JSON

---

## Validation Checklist

After building, validate:
- [ ] **Quality**: Is content actually usable by students?
- [ ] **Coherence**: Do modules flow logically?
- [ ] **Completeness**: Are exercises appropriate for lessons?
- [ ] **Performance**: Course generation takes < 10 minutes?
- [ ] **Value**: Would educators use this as a starting point?

---

## Decision Point

### ✅ If Successful
- Proceed with full transformation (see COURSEAGENT_TRANSFORMATION_PLAN.md)
- Add incremental features: notebooks, assessments, slides
- Gather educator feedback
- Consider publishing prototype for community testing

### ⚠️ If Needs Iteration
- Refine agent prompts (most common issue)
- Test different course topics
- Adjust learning objective specificity
- Improve exercise quality

### ❌ If Not Viable
- Reassess approach
- Consider simpler scope (outline-only tool)
- Pivot to different use case

---

## Key Files to Create/Modify

### New Files (Create)
```
cmbagent/agents/
  course_planner.py
  course_planner.yaml
  lesson_writer.py
  lesson_writer.yaml
  slide_generator.py
  slide_generator.yaml
  notebook_exercise_creator.py
  notebook_exercise_creator.yaml
  content_reviewer.py
  content_reviewer.yaml

cmbagent/examples/
  reference_courses/
    example_slidev_course_1.md
    example_slidev_course_2.md
    example_notebook_1.ipynb
    example_notebook_2.ipynb
    README.md  # Explains how to add more examples

tests/
  test_course_creation.py
```

### Modified Files
```
cmbagent/cmbagent.py          # Add create_course() function
cmbagent/cli.py               # Add CLI command
README.md                     # Add course creation docs
pyproject.toml                # Add nbformat dependency
```

---

## Quick Start Commands

```bash
# Setup
git checkout -b prototype/course-creation

# Add your reference courses
mkdir -p cmbagent/examples/reference_courses
# Copy your best Slidev courses and Jupyter notebooks here

# Test as you build
python -c "from cmbagent.agents.course_planner import *; test_planner()"
python -c "from cmbagent.agents.lesson_writer import *; test_lesson()"
python -c "from cmbagent.agents.slide_generator import *; test_slides()"
python -c "from cmbagent.agents.notebook_exercise_creator import *; test_notebook()"

# End-to-end test
cmbagent create-course --topic "Python Basics" --modules 3

# Full test
cmbagent create-course --topic "Python Programming Fundamentals" --modules 5

# Validate outputs
cd Python_Programming_Fundamentals/slides
npx slidev module_1.md  # Test Slidev slides

cd ../notebooks
jupyter lab module_1_exercises.ipynb  # Test notebooks
```

---

## Success Metrics

**Prototype is successful if:**
1. Generates 5-module course (lessons + slides + notebooks) in < 15 minutes
2. Content is 70%+ usable without major edits
3. **Slidev slides render correctly** and follow good presentation practices
4. **Jupyter notebooks run without errors** and have proper exercise structure
5. Learning objectives are clear and measurable
6. Exercises match lesson difficulty
7. Course has logical progression
8. Generated content matches style of reference examples

**Next Steps After Success:**
- Add formal assessments/quizzes
- Implement code validation (auto-run and test exercises)
- Add advanced pedagogical review agent
- Improve with RAG agents for teaching methods
- Add video script generation
- Support more output formats (PDF, HTML)

---

## Risk Mitigation

**Risk**: Agent output quality is poor
- **Mitigation**: Iterate on YAML prompts, use few-shot examples

**Risk**: Course lacks coherence across modules
- **Mitigation**: Strengthen context passing, add prerequisite tracking

**Risk**: Takes too long to generate
- **Mitigation**: Use faster model for non-critical tasks, parallelize agents

**Risk**: Output format is inconsistent
- **Mitigation**: Add response formatters (like existing agent formatters)

---

## Resources Needed

- OpenAI API key (GPT-4 recommended for quality)
- ~2-4 weeks developer time
- 2-3 educators for content review (optional but valuable)

---

**Ready to start?** Begin with Phase 0: Setup and work through systematically! 🚀
