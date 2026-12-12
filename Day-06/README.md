# Introduction to YAML

### What is YAML?

YAML stands for **YAML Ain't Markup Language**. It is a human-readable data serialization language used to store and exchange structured data.

### Features of YAML

- YAML is easy to read and write.
- It uses indentation (spaces) to define the structure.
- It uses key-value pairs to store data.
- It is widely used in DevOps tools and configuration files.
- YAML supports multiple data types.
- YAML files use `.yml` or `.yaml` extensions.

# Data Types in YAML

There are three main data structures used in YAML:

### 1. Scalars

Scalars represent single values such as strings, integers, floats, booleans, and null.

**Example:**

```yaml
name: Harsh
age: 23
percentage: 85.5
is_student: true
address: null
```

### 2. Dictionaries (Maps)

Dictionaries store data in key-value pairs.

**Example:**

```yaml
student:
  name: Harsh
  age: 23
  course: DevOps
```

### 3. Lists (Arrays)

Lists are used to store multiple values in a single variable. Each item starts with a hyphen (`-`).

**Example:**

```yaml
skills:
  - Linux
  - Docker
  - Kubernetes
  - AWS
```

# How to Validate a YAML File?

You can check whether your YAML file has correct syntax using the following methods:

1. **Online YAML Validator:** Visit [YAML Lint](https://www.yamllint.com/) and paste your YAML code to check for syntax errors.
2. **VS Code Extension:** Install a YAML extension in Visual Studio Code to get syntax highlighting and validation support.

# Important YAML Rules

- Always use spaces instead of tabs for indentation.
- Keep indentation consistent.
- Use a colon (`:`) to separate keys and values.
- Use a hyphen (`-`) to define list items.
- YAML is case-sensitive.
- Use `#` to write comments.

**Example of a YAML Comment:**

```yaml
# This is a YAML comment
name: Harsh
```

**Note:** YAML is widely used in Kubernetes manifests, Docker Compose, Ansible playbooks, and CI/CD pipeline configuration files.
