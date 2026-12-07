## License

This project is licensed under the [MIT License](LICENSE).

# 🔁 Py2Lang: Python to Language Converter

## Project contribution

Explores source-to-source translation by converting Python examples into alternative programming-language representations.

## Architecture

```mermaid
flowchart LR
  I[Python source code] --> P[Parser and conversion logic]
  P --> T[Target-language templates]
  T --> O[Generated target-language code]
```

**Py2Lang** is a Jupyter Notebook-based tool that allows you to convert Python code snippets into equivalent code in other programming languages.

## 🚀 Features

* Convert Python code to other programming languages (e.g., C, C++, C#, Java, etc.)
* Modular and extendable structure — add more languages easily
* Clean, well-commented notebook interface
* Ideal for educational and learning purposes

## 📁 File Structure

```
📦 Py2Lang
 ┣ 📄 Py2Lang.ipynb      # Main Jupyter Notebook with all logic
 ┗ 📄 README.md          # This file
```

## 🛠️ How to Use

1. Clone the repository:

   ```bash
   git clone https://github.com/AryaLolusare2712/Py2Lang.git
   cd Py2Lang
   ```

2. Open the Jupyter Notebook:

   ```bash
   jupyter notebook Py2Lang.ipynb
   ```

3. Follow the instructions within the notebook to convert Python code into your desired language.

## 🧠 Use Cases

* Learn syntax differences between programming languages
* Teach programming concepts across multiple languages
* Speed up manual code conversion during projects
* Help beginners understand structural programming patterns

## 📌 Requirements

* Python 3.x
* Jupyter Notebook
* Any additional libraries used in the notebook (listed inside)

Install Jupyter if you don’t have it:

```bash
pip install notebook
```
