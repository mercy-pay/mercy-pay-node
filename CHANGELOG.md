# Journal des changements

## 0.4.0 (9 décembre 2026)

- Nouveau moyen de paiement `'mercy_wallet'` : sur `payments.create()`, les devis de frais et les sessions de paiement (`payment_method_types`, `preferred_payment_method`). Le client valide dans son application Mercy Wallet, sans frais pour lui.
- `next_action.type` peut valoir `wallet_approval`, avec `approval_url` (à ouvrir sur le téléphone ou à montrer en QR code) et `expires_at` (15 minutes).
- Nouveau : `topUps` (recharger le solde d'un partenaire de transfert) et `payoutBatches` (jusqu'à 100 retraits en un appel).
- Nouveau : `client_reference`, `sender`, `recipient` et `purpose` sur les retraits, `to_provider` sur les virements entre soldes.
- Nouveau : `paymentLinks.duplicate()` et `paymentLinks.unarchive()` sur les liens de paiement.
- Nouveaux événements : `payout.created` et `payout.processing`.

## 0.3.0 (18 novembre 2026)

- Paramètres typés pour chaque méthode, générés depuis la référence de l'API. Un champ obligatoire oublié ou une valeur inconnue est signalé à la compilation. **À vérifier** : du code qui passait un objet incomplet peut ne plus compiler.
- Nouveau : `COUNTRIES`, `EVENT_TYPES` et les types `MobileMoneyProvider`, `CountryCode`, `EventType`.
- Nouveau : `payments.waitForFinalStatus()` et `checkoutSessions.waitForCompletion()`.
- Nouveau : `testHelpers.mobileMoneyNumbers()` et `testHelpers.mobileMoneyNumber(provider, outcome)`.

## 0.2.0 (17 novembre 2026)

- Nouveau : `mercyPay.embedDomains`, pour les sites autorisés à afficher le paiement intégré.
- Les sessions de paiement acceptent `ui_mode: "embedded"` et renvoient un `client_secret` typé. Voir le [paiement intégré](https://docs.mercy-pay.com/payments/embedded).
- Les webhooks sont décrits dans la référence de l'API.

## 0.1.0 (16 novembre 2026)

- Première version : client typé pour toute l'API v1, pagination, erreurs typées, nouvelles tentatives et vérification des webhooks.
