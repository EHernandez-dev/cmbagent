# CourseAgent Transformation Plan

> **Goal**: Transform CMBAgent from a scientific research system into a course/workshop creation system

**Estimated Time**: 4-6 months | **Effort**: ~13,000 lines changed

---

## Progress Tracker

- [ ] Phase 0: Preparation (1-2 weeks)
- [ ] Phase 1: Core Infrastructure (2-3 weeks)
- [ ] Phase 2: Domain Components (3-4 weeks)
- [ ] Phase 3: RAG Agents (1 week)
- [ ] Phase 4: Specialized Agents (3-4 weeks)
- [ ] Phase 5: Handoffs & Functions (1-2 weeks)
- [ ] Phase 6: Response Formatters (1 week)
- [ ] Phase 7: User Interfaces (2 weeks)
- [ ] Phase 8: Testing (2-3 weeks)
- [ ] Phase 9: Documentation (1-2 weeks)

---

## Phase 0: Preparation (1-2 weeks)

### Tasks
- [ ] Create new branch: `feature/courseagent-transformation`
- [ ] Document all cosmology-specific code locations
- [ ] Research pedagogical frameworks (Bloom's taxonomy, backward design)
- [ ] Define output formats: markdown, slides, notebooks, video scripts
- [ ] Identify educational RAG knowledge sources

---

## Phase 1: Core Infrastructure (2-3 weeks)

### 1.1 Rename & Configuration
- [ ] Decide: Keep generic name or rename to `courseagent`
- [ ] Update `pyproject.toml` package name
- [ ] Update CLI commands in `cli.py`
- [ ] Update import statements

### 1.2 Context Management
**File**: `cmbagent/context.py`
- [ ] Add education-specific fields:
```python
shared_context = {
    'course_specification': {},
    'learning_objectives': [],
    'covered_concepts': [],
    'difficulty_level': 'beginner',
    'prerequisites': [],
    'module_structure': {},
    'assessment_strategy': {}
}
```

### 1.3 Output Structure
**File**: `cmbagent/utils.py`
- [ ] Change output directories to:
```
course_outline/
modules/
  module_1/
    lectures/
    exercises/
    assessments/
    notebooks/
    resources/
instructor_materials/
student_materials/
logs/, context/, cost/
```

---

## Phase 2: Domain Components (3-4 weeks)

### 2.1 Replace Keywords (~10,410 lines)
- [ ] Delete: `cmbagent/keywords/` directory
- [ ] Create: `cmbagent/pedagogy/` with:
  - `blooms_taxonomy.json`
  - `learning_objectives_templates.json`
  - `assessment_rubrics.json`
  - `prerequisite_trees.json`

### 2.2 Replace Literature Search
**File**: `cmbagent/literature.py` → `curriculum_resources.py`
- [ ] Remove arxiv-specific code
- [ ] Add: GitHub educational repo search
- [ ] Add: YouTube tutorial search
- [ ] Add: Course platform scraping (Coursera, edX syllabi)

### 2.3 Replace Data Retriever
**File**: `cmbagent/data_retriever.py` → `resource_curator.py`
- [ ] Remove cosmology datasets
- [ ] Add: UCI ML repo, Kaggle datasets
- [ ] Add: Educational code snippet retrieval

### 2.4 Update VLM
**Files**: `cmbagent/vlm_utils.py`, `cmbagent/vlm_injections.py`
- [ ] Update prompts: "evaluate plot" → "evaluate slide/diagram quality"
- [ ] Add: Accessibility checks (contrast, font size)

---

## Phase 3: RAG Agents (1 week)

### 3.1 Delete Scientific RAG Agents
**Directory**: `cmbagent/agents/rag_agents/`
- [ ] Delete: `camb.py`, `classy.py`, `classy_sz.py`, `cobaya.py`, `getdist.py`
- [ ] Delete: `planck.py`, `act.py`, `cosmocnc.py`, `camels.py`
- [ ] Keep: `memory.py`

### 3.2 Create Educational RAG Agents
**Directory**: `cmbagent/agents/rag_agents/`
- [ ] Create: `bloom_taxonomy.py` + `.yaml` (learning objectives)
- [ ] Create: `teaching_methods.py` + `.yaml` (pedagogy best practices)
- [ ] Create: `assessment_design.py` + `.yaml` (assessment strategies)
- [ ] Create: `course_design.py` + `.yaml` (curriculum design)
- [ ] Create: `active_learning.py` + `.yaml` (engagement strategies)

---

## Phase 4: Specialized Agents (3-4 weeks)

### 4.1 Planning Agents (Modify Existing)

**`task_improver.py` → `course_spec_improver.py`**
- [ ] Update YAML: Clarify audience, prerequisites, duration, learning outcomes

**`planner.py` → `curriculum_designer.py`**
- [ ] Update YAML: Design modules, lessons, progression using backward design

**`plan_reviewer.py` → `pedagogical_reviewer.py`**
- [ ] Update YAML: Review for pedagogical soundness, pacing, objectives

### 4.2 Content Creation Agents (New)

- [ ] Create: `lecture_writer.py` + `.yaml` (conceptual explanations)
- [ ] Create: `example_generator.py` + `.yaml` (worked examples)
- [ ] Create: `exercise_creator.py` + `.yaml` (practice problems)
- [ ] Create: `assessment_designer.py` + `.yaml` (quizzes, exams, rubrics)
- [ ] Create: `project_architect.py` + `.yaml` (capstone projects)
- [ ] Create: `slide_designer.py` + `.yaml` (presentation content)
- [ ] Create: `notebook_creator.py` + `.yaml` (Jupyter notebooks)

### 4.3 Code Agents (Modify Existing)

**`engineer.py` → `code_example_engineer.py`**
- [ ] Update YAML: Prioritize clarity, comments, pedagogical value

**`executor.py` → `exercise_validator.py`**
- [ ] Update YAML: Test code + validate pedagogical appropriateness

### 4.4 Quality Control Agents (New)

- [ ] Create: `difficulty_calibrator.py` + `.yaml` (difficulty progression)
- [ ] Create: `prerequisites_checker.py` + `.yaml` (dependency validation)
- [ ] Create: `content_quality_judge.py` + `.yaml` (VLM quality eval)

### 4.5 Research Agents (Modify)

**`researcher.py` → `curriculum_researcher.py`**
- [ ] Update YAML: Research existing courses, identify best practices

- [ ] Create: `resource_curator.py` + `.yaml` (find external resources)

---

## Phase 5: Handoffs & Functions (1-2 weeks)

### 5.1 Update Agent Transitions
**File**: `cmbagent/hand_offs.py`
- [ ] Replace research transitions with education transitions:
```python
if "need_lecture_content": return "lecture_writer"
if "need_exercises": return "exercise_creator"
if "need_assessment": return "assessment_designer"
if "need_code_example": return "code_example_engineer"
```

### 5.2 Update Functions
**File**: `cmbagent/functions.py`
- [ ] Remove: Cosmology calculation functions
- [ ] Add: `create_learning_objective(topic, bloom_level)`
- [ ] Add: `assess_prerequisite_coverage(current, all_modules)`
- [ ] Add: `calculate_cognitive_load(content)`
- [ ] Add: `generate_rubric(assignment, max_points)`

---

## Phase 6: Response Formatters (1 week)

### Modify Existing
- [ ] `engineer_response_formatter.py` → `code_example_formatter.py`
- [ ] `researcher_response_formatter.py` → `curriculum_researcher_formatter.py`
- [ ] `planner_response_formatter.py` → `curriculum_designer_formatter.py`

### Create New
- [ ] `lecture_writer_formatter.py`
- [ ] `exercise_creator_formatter.py`
- [ ] `assessment_designer_formatter.py`

---

## Phase 7: User Interfaces (2 weeks)

### 7.1 CLI
**File**: `cmbagent/cli.py`
- [ ] Add commands:
```bash
courseagent create-course --topic "Python" --duration 10
courseagent create-workshop --topic "Git" --duration 2
```

### 7.2 Streamlit GUI
**File**: `cmbagent/gui/gui.py`
- [ ] Update title: "CMBAgent" → "CourseAgent"
- [ ] Update prompts: "What course would you like to create?"
- [ ] Update output display for course materials

### 7.3 Next.js UI
**Directory**: `cmbagent-ui/`
- [ ] Update `components/TaskInput.tsx` → course specification form
- [ ] Update `components/ResultDisplay.tsx` → course structure display
- [ ] Update all copy: "Scientific Task" → "Course Topic"

### 7.4 FastAPI Backend
**File**: `backend/main.py`
- [ ] Update WebSocket messages for course creation
- [ ] Add endpoint: Download course materials (ZIP)

---

## Phase 8: Testing (2-3 weeks)

### Create New Tests
**Directory**: `tests/`
- [ ] `test_curriculum_designer.py` (course planning)
- [ ] `test_lecture_writer.py` (content generation)
- [ ] `test_exercise_creator.py` (exercise generation)
- [ ] `test_code_example_engineer.py` (code examples)
- [ ] `test_assessment_designer.py` (assessments)
- [ ] `test_prerequisites_checker.py` (dependency validation)
- [ ] `test_end_to_end_course.py` (full course creation)

### Manual Testing
- [ ] Create test course: Python programming
- [ ] Create test course: Data science
- [ ] Create test workshop: Git basics (2 hours)
- [ ] Expert review by educators

---

## Phase 9: Documentation (1-2 weeks)

### Update Docs
- [ ] Rewrite `README.md` for course creation
- [ ] Update/create `COURSEAGENT_STRUCTURE.md`
- [ ] Create tutorial: "Create Your First Course"

### Create Examples
- [ ] Generate: `examples/python_for_beginners/`
- [ ] Generate: `examples/data_science_bootcamp/`
- [ ] Generate: `examples/git_workshop/`

### Deploy
- [ ] Update `pyproject.toml`
- [ ] Publish to PyPI (if making public)
- [ ] Deploy web UI
- [ ] Create Docker container

---

## Success Criteria

✅ **Functional**
- Generate complete course from topic specification
- Produce lectures, exercises, assessments, notebooks
- Maintain coherent progression across modules
- Validate prerequisites and difficulty

✅ **Quality**
- Materials pass educator review
- Learning objectives are measurable
- Assessments align with objectives
- Code examples run without errors

✅ **Usability**
- Simple CLI/GUI interface
- Generate 10-week course in ~30-60 minutes
- Export to standard formats (markdown, PDF, .ipynb)
- Materials usable with minimal edits

---

## Quick Reference: File Changes

| Component | Action | Lines |
|-----------|--------|-------|
| Keywords | Replace | ~12,000 |
| RAG agents | Replace | ~500 |
| New agents | Create | ~3,000 |
| Core infrastructure | Modify | ~1,000 |
| Handoffs/Functions | Modify | ~500 |
| Formatters | Modify/Create | ~800 |
| UIs | Modify | ~1,500 |
| Tests | Create | ~2,000 |
| Docs | Create/Modify | ~3,000 |
| **TOTAL** | | **~13,000** |

---

## Next Steps

1. Review this plan and adjust as needed
2. Start with Phase 0 (Preparation)
3. Work through phases sequentially
4. Test after each major phase
5. Document learnings and adjustments

**Note**: This is a major transformation. Consider creating a parallel project rather than modifying CMBAgent directly, especially if you want to maintain the scientific research functionality.
