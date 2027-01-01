2.7.1
    # Repair production build, auth flows, test integrity, and migration tooling
    - Fix broken static serverUtils import that made every production build unloadable (white screen)
    - Fix Firebase config compiling to undefined in browser builds (process.env → import.meta.env)
    - Fix .data() calls on plain objects: session restore, Google login, and settings save
    - Email/password login now loads the Firestore user doc (roles/isAdmin)
    - Admin route guard now covers /a, not just /a/*
    - Fix guide-card navigation (wrong route name) and thermometer NaN
    - Booking deletion now asks for confirmation
    - Test setup no longer silences console.error or injects a dummy test into every spec file
    - Coverage now reports all src files honestly (store, router, data layer included)
    - Dependency sections corrected (firebase → deps; admin/tooling → devDeps); drop less-loader, @vitest/ui, dotenv-cli, babel config
    - Delete dead files: src/db.js, Foobar.vue, FacebookLogin.vue, stock public/index.html, prompts/ dumps, Vue-2 store mocks
    - Migration tooling runs again: ESM entry points, fixed template bugs, rollback finds executed migrations, portable service-account path
    - Firestore rules authored to match the app (committed, NOT deployed — see README)
    - Tighten CSP: drop 'unsafe-inline' from script-src; remove phantom functions config
    - Serve images from this site: Cloud Storage for Firebase now needs a paid plan, so every guide image was broken
    - Host on Lightsail instead of Firebase Hosting; login and data stay on Firebase

2.2.4
    # Final bug fixes: Booking/calendar element + Maps app bugs
    - Update teahub dependency
    - Add gotoItem method in Maps.vue
    - Adjust test emission index in MapFilters.spec

2.2.3 - 47645b0b82ea9839fd7cac2d49b2b6f4a122c3cf
    # Firebase config updates + improved analytics usage + user settings enhancements

   * .env.example
   ** Removed extra quotes and added VITE_FIREBASE_APP_ID to align with updated Firebase config.
   * README.md
   ** Documented common costly Firebase mistakes.
   * changelog.md
   ** Added entry for version 2.2.2 with new CSP header and Firebase dependency upgrades.
   * firebase.json
   ** Expanded Content-Security-Policy to include Google Tag Manager and additional Firebase endpoints.
   * package.json
   ** Bumped version from 2.2.1 to 2.2.3
   ** Updated teahub dependency to ^0.0.11
   * src/App.vue
   ** Appends uid to user object before calling fetchUser.
   ** Filters components (CleaningFilters.vue, MapFilters.vue)
   ** Removed repeated getAnalytics calls; now use pre-initialized firebaseAnalyics.
   * src/firebase.js
   ** Exported firebaseAnalyics initialized via getAnalytics.
   * src/router/index.js
   ** Standardized analytics events via the shared firebaseAnalyics instance.
   * src/utils/firestore.js
   ** Created updateFirestoreUser for secure user updates.
   ** Added getFirestoreUserPayload helper for consistent user doc structure.
   * src/views/Maps.vue
   ** Fixed typos in the allActivities computed property.
   * src/views/UserSettings.vue
   ** Expanded settings UI to handle:
   *** tab navigation
   *** user form updates
   *** password reset placeholders
   *** improved structure/styling
   ** Logs tab changes to analytics and integrates updateFirestoreUser for Firestore updates.

2.2.2 - 47645b0b82ea9839fd7cac2d49b2b6f4a122c3cf
    # Add CSP header & upgrade Firebase deps to v11, unify social logins under SocialLogin
    * firebase.json:
        ** Added Content-Security-Policy header
        ** Changed Cross-Origin-Opener-Policy and Cross-Origin-Embedder-Policy to unsafe-none
    * package-lock.json & package.json:
        ** Upgraded firebase from 9.x to ^11.1.0
        ** Updated various Firebase sub-deps (Firestore, Auth, etc.)
    * App.vue:
        ** Updated logic to dispatch fetchUser with firestoreUser.data() instead of the full doc snapshot
    * FacebookLogin.vue & GoogleLogin.vue:
        ** Consolidated into a single SocialLogin component for DRY code
    * SocialLogin.vue (new):
        ** Handles Google/Facebook sign-in from a single place
        ** Dispatches fetchUser with firestoreUser.data() on success
    * NavBar.vue:
        ** Added loading indicator for auth readiness
    * Login.vue:
        ** Replaced direct getAuth references with firebaseAuth import
        ** Passes response.user to fetchUser
    * Misc:
        ** Minor style changes, improved form validation, and updated store usage for user objects.

2.2.1 - 840892b40ee42f387de43046fa870c32a45ef5a8
    # User login/logout improvements
    * refactor:
       ** move Firebase initialization to a dedicated file
       ** adjust COOP/COEP headers under hosting
       ** add Font Awesome user-cog icon
       ** update version to 2.2.1
       ** and improve login flow and user settings page
       ** Support for a global `sleep` method
       ** navbar design changes

2.2.0 - f5c157e9981b3c8c25a2b492535d850eeb93f8a7
    * Removed:
    ** Jest config (jest.config.js) and Styleguidist config (styleguide.config.js).
    ** Old references to vue styleguidist commands from package.json.
    * Added:
    ** Documentation references pointing to the external [teahub] library.
    ** New todo.txt outlining next steps for integrating teahub icons.
    * Changed:
    ** Bumped version from 2.1.1 to 2.2.0 in package.json.
    ** Consolidated multiple teahub component imports into a single app.use(teahub) call in main.js.
    ** Minor UI updates in TrashAccordion.vue (structure changes to .trash-info) and MapFilters.vue (removal of inactive prop, added styling for active buttons).
    ** GoogleLogin.vue now returns a boolean from its googleLogin() method for better status handling.

2.1.1 - 820adb4e1af57f393f021d9e0aeff1f739ec26cb
    # Migrated to Vitest for testing, added coverage scripts, updated local activity thumbnails, and introduced new section & analytics improvements
    * Build & Testing
    ** Switched from vue-cli-service test:unit to Vitest
    ** Added a test:coverage script and a new vitest.config.js for configuration
    ** Removed several legacy test files no longer in use
    * Dependencies
    ** Bumped teahub from ^0.0.5 to ^0.0.6
    ** Incremented version from 2.1.0 to 2.1.1
    * Features & UI
    ** App.vue: Added a new centered AppSection that displays a copyright footer
    ** MapFilters.vue: Conditionally initializes Firebase Analytics in production mode; includes safer log event usage
    ** LOCAL Activities: Added thumbnail property to each activity object
    ** Maps.vue: Passed imageURL and isOnline props to activity cards for improved display and offline detection

2.1.0
    # Update ESLint + add Thermometer page
    * ESLint (.eslintrc.js)
    ** Added "Thermometer" to recognized component names
    ** Cleaned up whitespace rules (removed trailing spaces, standardized arrow-parens and indent)
    * Git Ignore & Environment
    ** Added /.attic to .gitignore
    * Created new .nvmrc specifying Node v20.8.0
    * New Public Index
    ** Introduced public/index.html with Firebase Hosting setup and sample usage instructions
    * Thermometer Feature
    ** Added src/components/entities/Thermometer.vue with a dynamic progress bar
    ** Created src/views/ThermometerPage.vue and hooked into router (/thermometer)
    * Other Minor Updates
    ** Removed Foobar route
    ** Tidied main.js by commenting out the unused spinner import
    ** Minor whitespace/style fixes across files

2.0.0
	* Teahub integreation
	** Almost all components moved into a public repo

1.1.0
	* General bugs and better pages

1.0.0
	* Moved over to vite
	* Moved over to vue3

0.1.3
  * Install vue-cal and demo on home page
	* Groundwork for logging in and users
	* Amenities section and base components
	* Setup more dev environment factors:
	** Jest (w/ bad coverage unfortunately)
	** This changelog file

0.1.2
   * All the firebase login + Vuefire stuff

	* Completed firebase hosting via git hooks
    
   * Start linting jsdocs
   
   * Start production via .env file
   
   * App layout configured
   
   * Vuex installed
   
   * Perma collapse navbar because it looks better
   
   * Todos for optimal login page
   ** Biggest thing is all user content needs to be loaded behind a splash.
   ** Currently, user content is being handled in vuex and main.
   ** Splash screen can be main background and then content-sections may be able to go into an `is-showing` state when content is loaded
   
   * loading bar/shimmer component
