## Steps to Publish the pubsublib package on PyPI:

1. Install or upgrade `build`:
    ```bash
    python3 -m pip install --upgrade build
    ```

2. Run the following command from the same directory where `pyproject.toml` is located:
    ```bash
    python3 -m build
    ```
    This command should output a lot of text and once completed should generate two files in the `dist` directory.

3. Install or upgrade `twine`:
    ```bash
    python3 -m pip install --upgrade twine
    ```

4. Upload to TestPyPI:
    ```bash
    python3 -m twine upload --repository testpypi dist/*
    ```
    When prompted, enter your credentials:
    - Username: `__token__`
    - Password: "Enter Token from Service Credentials Sheet"
    ```
