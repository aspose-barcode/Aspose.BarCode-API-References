---
title: Aspose::BarCode::BarCodeRecognition::Iso15415Quality class
linktitle: Iso15415Quality
second_title: Aspose.BarCode for C++ API Reference
description: 'Aspose::BarCode::BarCodeRecognition::Iso15415Quality class. Represents barcode quality assessment results according to ISO/IEC 15415 in C++.'
type: docs
weight: 2200
url: /cpp/aspose.barcode.barcoderecognition/iso15415quality/
---
## Iso15415Quality class


Represents barcode quality assessment results according to ISO/IEC 15415.

```cpp
class Iso15415Quality : public System::Object
```

## Methods

| Method | Description |
| --- | --- |
| [get_AxialNonuniformity](./get_axialnonuniformity/)() const | Gets the axial nonuniformity grade based on differences in module spacing along the two axes. |
| [get_Decode](./get_decode/)() const | Gets the decode grade indicating whether the barcode can be decoded using the reference decode algorithm. |
| [get_DecodeFailureReason](./get_decodefailurereason/)() const | Gets the reason why the reference decode algorithm failed to decode the barcode. |
| [get_DetailedGrades](./get_detailedgrades/)() const | Gets additional quality grades, including symbology-specific checks. |
| [get_FixedPatternDamage](./get_fixedpatterndamage/)() const | Gets the fixed pattern damage grade based on defects in the barcode's fixed patterns. |
| [get_Grade](./get_grade/)() const | Gets the overall barcode quality grade according to ISO/IEC 15415. |
| [get_GridNonuniformity](./get_gridnonuniformity/)() const | Gets the grid nonuniformity grade based on deviations of module positions from the ideal grid. |
| [get_Modulation](./get_modulation/)() const | Gets the modulation grade based on variations in reflectance contrast between barcode modules. |
| [get_PrintGrowthX](./get_printgrowthx/)() const | Gets the horizontal print growth quality grade. |
| [get_PrintGrowthY](./get_printgrowthy/)() const | Gets the vertical print growth quality grade. |
| [get_SymbolContrast](./get_symbolcontrast/)() const | Gets the symbol contrast grade based on the difference between maximum and minimum reflectance. |
| [get_UnusedErrorCorrection](./get_unusederrorcorrection/)() const | Gets the unused error correction grade based on the remaining error correction capacity. |
## See Also

* Namespace [Aspose::BarCode::BarCodeRecognition](../)
* Library [Aspose.BarCode for C++](../../)
