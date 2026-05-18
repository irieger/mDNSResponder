# Repository state is broken

The Windows build files reference a file that is missing:

```
./mDNSWindows/SystemService/mDNSResponder.vcxproj:    <ClCompile Include="..\..\mDNSMacOSX\LegacyNATTraversal.c" />
./mDNSWindows/SystemService/mDNSResponderDLL.vcxproj.filters:    <ClCompile Include="..\..\mDNSMacOSX\LegacyNATTraversal.c">
./mDNSWindows/SystemService/mDNSResponderDLL.vcxproj:    <ClCompile Include="..\..\mDNSMacOSX\LegacyNATTraversal.c" />
./mDNSWindows/SystemService/mDNSResponder.vcxproj.filters:    <ClCompile Include="..\..\mDNSMacOSX\LegacyNATTraversal.c">
```
