# Documentation Vault loader

Before implementation, read and apply the canonical global bootstrap:
`/Users/Artem/.zenflow/worktrees/documentation-vault/KB/reusable/GLOBAL_RULES_BOOTSTRAP.md`.
Resolve the active app only by these exact project selectors and read its Vault manifest:

- `MVVMExample.xcodeproj` → `/Users/Artem/.zenflow/worktrees/documentation-vault/KB/apps/MVVMExample/MANIFEST.md`
- `AllArchitectureCases/01-swiftui-native-state-mv/SwiftUINativeStateCase.xcodeproj` → `/Users/Artem/.zenflow/worktrees/documentation-vault/KB/apps/MVVMExample/MANIFEST.md`
- `AllArchitectureCases/02-mvvm-explicit-intents/ExplicitIntentMVVMCase.xcodeproj` → `/Users/Artem/.zenflow/worktrees/documentation-vault/KB/apps/MVVMExample/MANIFEST.md`
- `AllArchitectureCases/03-coordinator-flow/CoordinatorFlowCase.xcodeproj` → `/Users/Artem/.zenflow/worktrees/documentation-vault/KB/apps/MVVMExample/MANIFEST.md`
- `AllArchitectureCases/04-clean-layered/CleanLayeredCase.xcodeproj` → `/Users/Artem/.zenflow/worktrees/documentation-vault/KB/apps/MVVMExample/MANIFEST.md`
- `AllArchitectureCases/05-modular-feature-sliced/ModularFeatureSlicedCase.xcodeproj` → `/Users/Artem/.zenflow/worktrees/documentation-vault/KB/apps/MVVMExample/MANIFEST.md`
- `AllArchitectureCases/06-hexagonal-ports-adapters/HexagonalPortsAdaptersCase.xcodeproj` → `/Users/Artem/.zenflow/worktrees/documentation-vault/KB/apps/MVVMExample/MANIFEST.md`
- `AllArchitectureCases/07-redux-elm-udf/ReduxElmUDFCase.xcodeproj` → `/Users/Artem/.zenflow/worktrees/documentation-vault/KB/apps/MVVMExample/MANIFEST.md`
- `AllArchitectureCases/08-tca/TCACase.xcodeproj` → `/Users/Artem/.zenflow/worktrees/documentation-vault/KB/apps/MVVMExample/MANIFEST.md`
- `AllArchitectureCases/09-reactorkit-reactor-style/ReactorStyleCase.xcodeproj` → `/Users/Artem/.zenflow/worktrees/documentation-vault/KB/apps/MVVMExample/MANIFEST.md`
- `AllArchitectureCases/10-mvc-massive-viewcontroller-migration/MVCMigrationCase.xcodeproj` → `/Users/Artem/.zenflow/worktrees/documentation-vault/KB/apps/MVVMExample/MANIFEST.md`
- `AllArchitectureCases/11-mvp-passive-view/MVPPassiveViewCase.xcodeproj` → `/Users/Artem/.zenflow/worktrees/documentation-vault/KB/apps/MVVMExample/MANIFEST.md`
- `AllArchitectureCases/12-vip-clean-swift/VIPCleanSwiftCase.xcodeproj` → `/Users/Artem/.zenflow/worktrees/documentation-vault/KB/apps/MVVMExample/MANIFEST.md`
- `AllArchitectureCases/13-viper/VIPERArchitectureCase.xcodeproj` → `/Users/Artem/.zenflow/worktrees/documentation-vault/KB/apps/MVVMExample/MANIFEST.md`
- `AllArchitectureCases/14-ribs/RIBsCase.xcodeproj` → `/Users/Artem/.zenflow/worktrees/documentation-vault/KB/apps/MVVMExample/MANIFEST.md`

For work spanning multiple listed apps, load each applicable app boundary. If project identity
or the canonical Vault source is missing or ambiguous, stop before implementation.
This file is only a source locator; all substantive rules, skills, app decisions, and CI gate
logic remain in the Vault. It does not modify Codex settings or persistent sessions.
