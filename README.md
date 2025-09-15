# 3mf_bambu2prusa

This application converts 3mf files that may contain colored, painted models created with Bambu Slicer to PrusaSlicer-compatible files. This was created by analyzing 3mf files directly and not by following the 3mf specification.

## Purpose

Bambu Slicer and PrusaSlicer are two popular slicers for 3D printing. While both use the 3mf file format, they have different ways of storing information about multi-color prints. This tool bridges that gap, allowing users to slice a model in Bambu Slicer and then open it in PrusaSlicer without losing the color information.

## How it Works

The conversion process involves the following steps:

1.  **Decompression**: The input 3mf file (which is a zip archive) is decompressed into a temporary directory.
2.  **Model Conversion**: The script reads the `.model` files from the Bambu 3mf file and converts them to a Prusa-compatible format. This is done by:
    *   Replacing Bambu-specific XML namespaces and attributes with their PrusaSlicer equivalents.
    *   Extracting the relevant model data.
3.  **Injection**: The converted model data is injected into a Prusa-compatible 3mf template.
4.  **Recompression**: The modified files are recompressed into a new 3mf file.

## File Structure

The repository has the following structure:

```
.
├── 3mf_template
│   ├── 3D
│   │   └── 3dmodel_template.xml
│   ├── _rels
│   │   └── .rels_template.xml
│   └── [Content_Types].xml
├── main_str.py
├── main_xml.py
├── README.md
└── requirements.txt
```

*   `main_str.py`: The main script that runs the GUI and the conversion process. This is the recommended script to use.
*   `main_xml.py`: A development/testing script that uses a different method for XML manipulation. It is not recommended for general use.
*   `3mf_template/`: A directory containing the template files for a Prusa-compatible 3mf file.
*   `requirements.txt`: A file listing the Python dependencies for this project.

## Setup and Usage

To use the tool, follow these steps:

1.  **Install requirements**:

    ```
    pip install -r requirements.txt
    ```

2.  **Start the GUI**:

    ```
    python main_str.py
    ```

3.  **Select Files**:
    *   Click the "Select Input Bambu 3mf" button to choose the file you want to convert.
    *   Click the "Select Output Prusa 3mf" button to choose where to save the converted file.

4.  **Process**:
    *   Click the "Process" button to start the conversion.
    *   The status label will show the progress and any errors that occur.

## Contributing

Pull requests are welcome. For major changes, please open an issue first to discuss what you would like to change.
