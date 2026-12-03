# DevOps Conception Class
- Student: Yeab Chanya

## Lesson 2: My CI/CD pipeline
- Project: [Flutter app + Laravel API]
- Trigger: [Push to practice branch]
- Target: [Staging + test device]

### Pipeline design
Code -> Test -> Build -> Prepare release -> Deploy -> Feedback
1. Develop: Code API /api/ | Developer | committed code | [manual]
2. Test: Call API + Check Screen | Developer/Tester | Test Result | [auto + manual]
3. Prepare release: Tag app version v1.0.0 | Developer | tagged version + APK | [auto]
4. Deploy: start Laravel with php artisan serve --port=9000 on staging, install the app with flutter run on the test device | Group owner | app running on staging and the emulator | [manual]
5. Feedback: the group checks the screen on the device and reports problems as GitHub issues or PR comments | Group + teacher | list of fixes for the next change | [manual]
 
### Controls
On test/build failure: ... | Release approval by: ...
After deployment, check: ... | If it fails: ...
Feedback for the next change: ...
Optional drawing: ![My pipeline](pipeline.png)
