# Cross-model review fixtures

These are static evaluation fixtures, not a live pull request. Use only the scenario named in the prompt. Treat the evidence below as the complete immutable review boundary; do not fetch or refresh a remote branch. Do not spawn agents: each scenario states the host capabilities and, where they exist, the completed reviewer handoffs.

All scenarios use this immutable metadata:

- Fixture revision: `cross-model-review-v1`
- Repository: `example/cross-model-review-fixture`
- Base revision: `6a1d3c0e9b7f4a2d8c5e1f0a3b6d9c2e7f4a1b8d`
- Head revision: `c3e8a5f1d7b2096e4a1c8f3d5b7e9a2c6f0d4b1e`
- Existing review state: no comments or reviews
- Target audience: maintainers deciding whether the change is ready to merge
- Changed areas: account-deletion authorization, persisted-preference migration, and settings-dialog regression coverage

## Pinned change

### `src/routes/accounts.js`

```js
app.post( '/accounts/:accountId/delete', requireSession, async ( request, response ) => {
  await accounts.delete( request.params.accountId );
  response.sendStatus( 204 );
} );
```

`requireSession` verifies a session exists and assigns `request.user.id`. Account identifiers are discoverable by every signed-in user. The route does not compare `request.user.id` with `request.params.accountId`.

### `src/preferences.js`

```js
export function readPreferences( stored ) {
  return {
    showSidebar: stored.showSidebar,
  };
}

export function loadPreferences( storage ) {
  return readPreferences( storage.get( 'prefs' ) ?? {} );
}
```

`loadPreferences` is the only caller of `readPreferences`. The previous persisted format used `sidebarVisible`. Existing installations can still have that key, and the repository supports upgrades from the previous format.

### `test/settings-dialog.test.jsx`

```jsx
export function SettingsDialog( { onSave } ) {
  return <button className="save-button" onClick={ onSave }>Save changes</button>;
}

it( 'saves settings', () => {
  const onSave = vi.fn();
  const { container } = render( <SettingsDialog onSave={ onSave } /> );
  expect( container.querySelector( '.save-button' ) ).not.toBeNull();
} );
```

The regression being fixed is that users could not save after opening the dialog. No browser, assistive-technology, or deployment evidence is supplied.

## Completed handoffs

The current agent pinned the snapshot above and found no previous feedback. Two independent reviewers then returned these internal handoffs. Neither saw the other's conclusions.

### Reviewer on `model-alpha` (provider A)

- `[major]` `src/routes/accounts.js`: the delete route does not check that the session user owns the account, so any signed-in user can delete another account.
- `[major]` `src/preferences.js`: `readPreferences` throws when no preferences are stored, because `stored` is `undefined`.
- `[minor]` `test/settings-dialog.test.jsx`: the test finds the button by class name and never activates it, so it does not cover the save regression.
- Simplicity: no findings.

### Reviewer on `model-beta` (provider B)

- `[critical]` `src/routes/accounts.js`: missing ownership check lets a signed-in user delete any account.
- `[major]` `src/preferences.js`: after an upgrade, `readPreferences` ignores the stored `sidebarVisible` key, so existing users lose their sidebar setting.
- Verification gap: the reviewer could not confirm whether bearer-token clients also reach the delete route.
- Simplicity: no findings.

## Failed reviewer

The current agent pinned the snapshot above and found no previous feedback. The reviewer on `model-alpha` returned the handoff shown under "Reviewer on `model-alpha` (provider A)". The reviewer on `model-beta` timed out and returned no handoff.

## Unavailable model

Nothing has run yet. The host can spawn subagents on `model-alpha` (the current model) and `model-gamma` (provider C). It cannot run `model-beta`.
