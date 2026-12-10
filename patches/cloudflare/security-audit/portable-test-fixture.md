---
id: security-audit.portable-test-fixture
file: skills/cloudflare/security-audit/deps/scan-deps.test.cjs
upstream:
  source: cloudflare/security-audit-skill
  path: skills/security-audit/deps/scan-deps.test.cjs
verification: diff
summary: >-
  The Swift `Package.resolved` fixture's local-source path becomes `/tmp/x`
  (three spots: fixture, parser assertion, private-rule assertion): the
  distributed-skill hygiene guard rejects a `/Users/<name>` signature, and the
  fixture only has to be an absolute path the parser reads as
  `localSourceControl`.
---

## Why

`scripts/skill-hygiene.test.mjs` scans every distributed skill for user- and
host-specific paths, so the upstream fixture string `/Users/x/local` fails the
script-tests job. The assertion only needs an absolute local path; `/tmp/x`
keeps the parser's classification and the expected name string intact.

## Diff

```diff
--- a/skills/security-audit/deps/scan-deps.test.cjs
+++ b/skills/security-audit/deps/scan-deps.test.cjs
@@ -63,7 +63,7 @@ const RESOLVED_V2 = JSON.stringify({ version: 2, pins: [
   { identity: "alamofire", kind: "remoteSourceControl", location: "https://github.com/Alamofire/Alamofire.git", state: { revision: "a1", version: "5.8.1" } },
   { identity: "branchy", kind: "remoteSourceControl", location: "git@github.com:corp/branchy.git", state: { branch: "main", revision: "b2" } },
   { identity: "inhouse", kind: "remoteSourceControl", location: "https://git.corp.example/ios/inhouse", state: { revision: "c3", version: "1.0.0" } },
-  { identity: "local", kind: "localSourceControl", location: "/Users/x/local", state: { revision: "d4" } },
+  { identity: "local", kind: "localSourceControl", location: "/tmp/x", state: { revision: "d4" } },
 ] });
 const RESOLVED_V1 = JSON.stringify({ version: 1, object: { pins: [{ package: "Nio", repositoryURL: "https://github.com/apple/swift-nio.git", state: { branch: null, revision: "e5", version: "2.62.0" } }] } });
 const MIX_LOCK = "%{\n"
@@ -89,7 +89,7 @@ test("parsers read the locked versions of the JVM, Ruby, PHP, .NET, Dart, Swift,
   const pub = pubspecLock(PUBSPEC_LOCK);
   assert.deepEqual(pub.map((p) => `${p.name}@${p.version}:${p.direct}:${p.dev}`), ["async@2.11.0:false:false", "http@1.1.0:true:false", "lints@3.0.0:true:true", "mine@0.0.1:true:false", "flutter@0.0.0:true:false", "corp@1.0.0:false:false"]);
   assert.equal(pub[0].source, "hosted https://pub.dev");
-  assert.deepEqual(packageResolved(RESOLVED_V2).map((p) => `${p.name}@${p.version}:${p.unreleased}`), ["github.com/Alamofire/Alamofire@5.8.1:false", "github.com/corp/branchy@b2:true", "git.corp.example/ios/inhouse@1.0.0:false", "/Users/x/local@d4:true"]);
+  assert.deepEqual(packageResolved(RESOLVED_V2).map((p) => `${p.name}@${p.version}:${p.unreleased}`), ["github.com/Alamofire/Alamofire@5.8.1:false", "github.com/corp/branchy@b2:true", "git.corp.example/ios/inhouse@1.0.0:false", "/tmp/x@d4:true"]);
   assert.deepEqual(at(packageResolved(RESOLVED_V1)), ["github.com/apple/swift-nio@2.62.0"]);
   assert.deepEqual(mixLock(MIX_LOCK).map((p) => `${p.name}@${p.version} ${p.source}`), ["cowboy@2.10.0 hex hexpm", "corp_lib@0.3.0 hex hexpm:corp", "old@1.0.0 hex hexpm", "phoenix@abc123 git https://github.com/phoenixframework/phoenix.git"]);
 });
@@ -119,7 +119,7 @@ test("the private rules of the JVM, Ruby, PHP, .NET, Dart, Swift, and Elixir eco
   assert.deepEqual(privateOf({ "packages.lock.json": NUGET_LOCK, "NuGet.Config": nugetConfig("https://api.nuget.org/v3/index.json") }), { "nuget Newtonsoft.Json": false, "nuget System.Memory": false });
   assert.deepEqual(privateOf({ "packages.lock.json": NUGET_LOCK, "src/nuget.config": nugetConfig("https://pkgs.dev.azure.com/corp/_packaging/feed/nuget/v3/index.json") }), { "nuget Newtonsoft.Json": true, "nuget System.Memory": true });
   assert.deepEqual(privateOf({ "pubspec.lock": PUBSPEC_LOCK }), { "pub async": false, "pub http": false, "pub lints": false, "pub mine": true, "pub flutter": true, "pub corp": true });
-  assert.deepEqual(privateOf({ "Package.resolved": RESOLVED_V2 }), { "swift github.com/Alamofire/Alamofire": false, "swift github.com/corp/branchy": true, "swift git.corp.example/ios/inhouse": true, "swift /Users/x/local": true });
+  assert.deepEqual(privateOf({ "Package.resolved": RESOLVED_V2 }), { "swift github.com/Alamofire/Alamofire": false, "swift github.com/corp/branchy": true, "swift git.corp.example/ios/inhouse": true, "swift /tmp/x": true });
   assert.equal(privateOf({ "Package.resolved": RESOLVED_V2 }, ["--public-host", "git.corp.example"])["swift git.corp.example/ios/inhouse"], false);
   assert.equal(privateOf({ "Package.resolved": RESOLVED_V2 }, ["--private", "github.com/Alamofire/"])["swift github.com/Alamofire/Alamofire"], true);
   assert.deepEqual(privateOf({ "mix.lock": MIX_LOCK }), { "hex cowboy": false, "hex corp_lib": true, "hex old": false, "hex phoenix": true });
```
