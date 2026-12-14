# PDFTools.SplitMerge Nuget Package
The PDFTools.SplitMerge package provides classes that allow for splitting/merging PDFs. The package is flexible and allows for processing PDFs in memory or by using file storage, whichever you prefer. On this page you will find real code examples of how to use the classes provided in the nuget package.

## Split By Ranges (File Storage)
### Code
```csharp
ISplitRangeParser splitRangeParser = new SplitRangeParser();
IStoragePdfSplitter pdfSplitter = new FileStoragePdfSplitter(splitRangeParser);
Attempt<IEnumerable<string>> splitAttempt = pdfSplitter.SplitByRanges(inputPdfPath, outputFolderPath, "1,3-5,8-16");

if (!splitAttempt.Success)
{
    Console.WriteLine(splitAttempt.ErrorMessage);
}
```

### Output
![PDF files created by splitting selected page ranges](https://raw.githubusercontent.com/bochia/PDFToolsCSharp/master/README-Images/split-by-ranges.png)

## Split By Ranges (In Memory)
### Code
```csharp
ISplitRangeParser splitRangeParser = new SplitRangeParser();
IMemoryPdfSplitter pdfSplitter = new MemoryPdfSplitter(splitRangeParser);
Attempt<IEnumerable<Stream>> splitAttempt = pdfSplitter.SplitByRanges(inputPdfStream, "1,3-5,8-16");

if (!splitAttempt.Success)
{
    Console.WriteLine(splitAttempt.ErrorMessage);
}
```

## Split By Interval (File Storage)
### Code
```csharp
ISplitRangeParser splitRangeParser = new SplitRangeParser();
IStoragePdfSplitter pdfSplitter = new FileStoragePdfSplitter(splitRangeParser);

Attempt<IEnumerable<string>> splitAttempt = pdfSplitter.SplitByInterval(inputPdfPath, 15, outputFolderPath);

if (!splitAttempt.Success)
{
    Console.WriteLine(splitAttempt.ErrorMessage);
}
```

### Output
![PDF files created by splitting at intervals](https://raw.githubusercontent.com/bochia/PDFToolsCSharp/master/README-Images/split-by-interval.png)


## Split By Interval (In Memory)
### Code
```csharp
ISplitRangeParser splitRangeParser = new SplitRangeParser();
IMemoryPdfSplitter pdfSplitter = new MemoryPdfSplitter(splitRangeParser);
Attempt<IEnumerable<Stream>> splitAttempt = pdfSplitter.SplitByInterval(inputPdfStream, 5);

if (!splitAttempt.Success)
{
    Console.WriteLine(splitAttempt.ErrorMessage);
}
```

## Merge (File Storage)
### Code
```csharp
List<string> pdfPaths = new List<string>();

IStoragePdfMerger pdfMerger = new FileStoragePdfMerger();
Attempt<string> mergeAttempt = pdfMerger.Merge(pdfPaths, outputFolderPath);

if (!mergeAttempt.Success)
{
    Console.WriteLine(mergeAttempt.ErrorMessage);
}
```

### Output
![Merged PDF file](https://raw.githubusercontent.com/bochia/PDFToolsCSharp/master/README-Images/merge.png)


## Merge (In Memory)
### Code
```csharp
List<Stream> pdfStreams = new List<Stream>();

IMemoryPdfMerger pdfMerger = new MemoryPdfMerger();
Attempt<Stream> mergeAttempt = pdfMerger.Merge(pdfStreams);

if (!mergeAttempt.Success)
{
    Console.WriteLine(mergeAttempt.ErrorMessage);
}
```

