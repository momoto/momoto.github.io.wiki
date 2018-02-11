#### iOSアプリ標準ディレクトリ

    NSLog(@"%@", NSHomeDirectory());
    // /Applications/0E8D7189-F1F4-4439-8DEF-ABA8FF61EB65

    NSLog(@"%@", NSTemporaryDirectory());
    // `NSHomeDirectory()`/tmp/
    
    NSLog(@"%@", NSSearchPathForDirectoriesInDomains(NSApplicationDirectory, NSUserDomainMask, YES));
    /* (
     "`NSHomeDirectory()`/Applications"
    ) */

    NSLog(@"%@", NSSearchPathForDirectoriesInDomains(NSDocumentDirectory, NSUserDomainMask, YES));
    /* (
     "`NSHomeDirectory()`/Documents"
     ) */
    
    NSLog(@"%@", NSSearchPathForDirectoriesInDomains(NSLibraryDirectory, NSUserDomainMask, YES));
    /* (
     "`NSHomeDirectory()`/Library"
     ) */
    
    NSLog(@"%@", NSSearchPathForDirectoriesInDomains(NSCachesDirectory, NSUserDomainMask, YES));
    /* (
     "`NSHomeDirectory()`/Library/Caches"
     )*/

- [iOS Standard Directories: Where Files Reside](https://developer.apple.com/library/ios/documentation/FileManagement/Conceptual/FileSystemProgrammingGuide/FileSystemOverview/FileSystemOverview.html#//apple_ref/doc/uid/TP40010672-CH2-SW4)
- [Choose the Right Way to Access Files](https://developer.apple.com/library/ios/documentation/FileManagement/Conceptual/FileSystemProgrammingGuide/AccessingFilesandDirectories/AccessingFilesandDirectories.html#//apple_ref/doc/uid/TP40010672-CH3-SW3)