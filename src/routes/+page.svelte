<script>
  import "../app.css";
</script>

<div class="drawer lg:drawer-open min-h-screen bg-base-100">
  <!-- TOGGLE (mobile only) -->
  <input id="admin-drawer" type="checkbox" class="drawer-toggle" />

  <!-- ================= CONTENT ================= -->
  <div class="drawer-content flex flex-col">
    <!-- NAVBAR -->
    <div class="navbar bg-base-100 shadow-sm px-4">
    <div class="navbar-start gap-2">
        <!-- ICON MENU: SELALU TAMPIL -->
        <label for="admin-drawer" class="btn btn-ghost btn-circle">
        <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5"
            fill="none" viewBox="0 0 24 24" stroke="currentColor">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
            d="M4 6h16M4 12h16M4 18h7" />
        </svg>
        </label>

        <span class="font-bold text-lg">Admin Dashboard</span>
    </div>

    <div class="navbar-end gap-2">
        <button class="btn btn-ghost btn-circle">🔔</button>
        <div class="avatar">
        <div class="w-8 rounded-full">
            <img src="https://i.pravatar.cc/100" />
        </div>
        </div>
    </div>
    </div>

    <!-- MAIN CONTENT -->
    <main class="p-6 space-y-6 overflow-y-auto">
      <!-- ======= PASTE SEMUA ISI MAIN CONTENT KAMU DI SINI ======= -->
    <div class="dropdown mb-12">
    <div tabindex="0" role="button" class="btn m-1">
        Theme
        <svg
        width="12px"
        height="12px"
        class="inline-block h-2 w-2 fill-current opacity-60"
        xmlns="http://www.w3.org/2000/svg"
        viewBox="0 0 2048 2048">
        <path d="M1799 349l242 241-1017 1017L7 590l242-241 775 775 775-775z"></path>
        </svg>
    </div>
    <ul tabindex="-1" class="dropdown-content bg-base-300 rounded-box z-1 w-52 p-2 shadow-2xl">
        <li>
        <input
            type="radio"
            name="theme-dropdown"
            class="theme-controller w-full btn btn-sm btn-block btn-ghost justify-start"
            aria-label="Default"
            value="default" />
        </li>
        <li>
        <input
            type="radio"
            name="theme-dropdown"
            class="theme-controller w-full btn btn-sm btn-block btn-ghost justify-start"
            aria-label="Dark"
            value="dark" />
        </li>    
        <li>
        <input
            type="radio"
            name="theme-dropdown"
            class="theme-controller w-full btn btn-sm btn-block btn-ghost justify-start"
            aria-label="Retro"
            value="retro" />
        </li>
        <li>
        <input
            type="radio"
            name="theme-dropdown"
            class="theme-controller w-full btn btn-sm btn-block btn-ghost justify-start"
            aria-label="Cyberpunk"
            value="cyberpunk" />
        </li>
        <li>
        <input
            type="radio"
            name="theme-dropdown"
            class="theme-controller w-full btn btn-sm btn-block btn-ghost justify-start"
            aria-label="Valentine"
            value="valentine" />
        </li>
        <li>
        <input
            type="radio"
            name="theme-dropdown"
            class="theme-controller w-full btn btn-sm btn-block btn-ghost justify-start"
            aria-label="Aqua"
            value="aqua" />
        </li>
    </ul>
    </div>

    <button class="btn btn-neutral">Neutral</button>
    <button class="btn btn-primary">Primary</button>
    <button class="btn btn-secondary">Secondary</button>
    <button class="btn btn-accent">Accent</button>
    <button class="btn btn-info">Info</button>
    <button class="btn btn-success">Success</button>
    <button class="btn btn-warning">Warning</button>
    <button class="btn btn-error">Error</button>

    <br>
    <div class="dropdown dropdown-start">
    <div tabindex="0" role="button" class="btn m-1">Click ⬇️</div>
    <ul tabindex="-1" class="dropdown-content menu bg-base-100 rounded-box z-1 w-52 p-2 shadow-sm">
        <li><a>Item 1</a></li>
        <li><a>Item 2</a></li>
    </ul>
    </div>

    <br>
    <!-- The button to open modal -->
    <a href="#my_modal_8" class="btn">open modal</a>

    <!-- Put this part before </body> tag -->
    <div class="modal" role="dialog" id="my_modal_8">
    <div class="modal-box">
        <h3 class="text-lg font-bold">Hello!</h3>
        <p class="py-4">This modal works with anchor links</p>
        <div class="modal-action">
        <a href="#" class="btn">OK</a>
        </div>
    </div>
    </div>

    <div class="card bg-primary text-primary-content w-96">
    <div class="card-body">
        <h2 class="card-title">Card title!</h2>
        <p>A card component has a figure, a body part, and inside body there are title and actions parts</p>
        <div class="card-actions justify-end">
        <button class="btn">Buy Now</button>
        </div>
    </div>
    </div>

    <br>
    <div class="overflow-x-auto">
    <table class="table">
        <!-- head -->
        <thead>
        <tr>
            <th>
            <label>
                <input type="checkbox" class="checkbox" />
            </label>
            </th>
            <th>Name</th>
            <th>Job</th>
            <th>Favorite Color</th>
            <th></th>
        </tr>
        </thead>
        <tbody>
        <!-- row 1 -->
        <tr>
            <th>
            <label>
                <input type="checkbox" class="checkbox" />
            </label>
            </th>
            <td>
            <div class="flex items-center gap-3">
                <div class="avatar">
                <div class="mask mask-squircle h-12 w-12">
                    <img
                    src="https://img.daisyui.com/images/profile/demo/2@94.webp"
                    alt="Avatar Tailwind CSS Component" />
                </div>
                </div>
                <div>
                <div class="font-bold">Hart Hagerty</div>
                <div class="text-sm opacity-50">United States</div>
                </div>
            </div>
            </td>
            <td>
            Zemlak, Daniel and Leannon
            <br />
            <span class="badge badge-ghost badge-sm">Desktop Support Technician</span>
            </td>
            <td>Purple</td>
            <th>
            <button class="btn btn-ghost btn-xs">details</button>
            </th>
        </tr>
        <!-- row 2 -->
        <tr>
            <th>
            <label>
                <input type="checkbox" class="checkbox" />
            </label>
            </th>
            <td>
            <div class="flex items-center gap-3">
                <div class="avatar">
                <div class="mask mask-squircle h-12 w-12">
                    <img
                    src="https://img.daisyui.com/images/profile/demo/3@94.webp"
                    alt="Avatar Tailwind CSS Component" />
                </div>
                </div>
                <div>
                <div class="font-bold">Brice Swyre</div>
                <div class="text-sm opacity-50">China</div>
                </div>
            </div>
            </td>
            <td>
            Carroll Group
            <br />
            <span class="badge badge-ghost badge-sm">Tax Accountant</span>
            </td>
            <td>Red</td>
            <th>
            <button class="btn btn-ghost btn-xs">details</button>
            </th>
        </tr>
        <!-- row 3 -->
        <tr>
            <th>
            <label>
                <input type="checkbox" class="checkbox" />
            </label>
            </th>
            <td>
            <div class="flex items-center gap-3">
                <div class="avatar">
                <div class="mask mask-squircle h-12 w-12">
                    <img
                    src="https://img.daisyui.com/images/profile/demo/4@94.webp"
                    alt="Avatar Tailwind CSS Component" />
                </div>
                </div>
                <div>
                <div class="font-bold">Marjy Ferencz</div>
                <div class="text-sm opacity-50">Russia</div>
                </div>
            </div>
            </td>
            <td>
            Rowe-Schoen
            <br />
            <span class="badge badge-ghost badge-sm">Office Assistant I</span>
            </td>
            <td>Crimson</td>
            <th>
            <button class="btn btn-ghost btn-xs">details</button>
            </th>
        </tr>
        <!-- row 4 -->
        <tr>
            <th>
            <label>
                <input type="checkbox" class="checkbox" />
            </label>
            </th>
            <td>
            <div class="flex items-center gap-3">
                <div class="avatar">
                <div class="mask mask-squircle h-12 w-12">
                    <img
                    src="https://img.daisyui.com/images/profile/demo/5@94.webp"
                    alt="Avatar Tailwind CSS Component" />
                </div>
                </div>
                <div>
                <div class="font-bold">Yancy Tear</div>
                <div class="text-sm opacity-50">Brazil</div>
                </div>
            </div>
            </td>
            <td>
            Wyman-Ledner
            <br />
            <span class="badge badge-ghost badge-sm">Community Outreach Specialist</span>
            </td>
            <td>Indigo</td>
            <th>
            <button class="btn btn-ghost btn-xs">details</button>
            </th>
        </tr>
        </tbody>
        <!-- foot -->
        <tfoot>
        <tr>
            <th></th>
            <th>Name</th>
            <th>Job</th>
            <th>Favorite Color</th>
            <th></th>
        </tr>
        </tfoot>
    </table>
    </div>

    <div class="tooltip" data-tip="hello">
    <button class="btn">Hover me</button>
    </div>
    <input type="checkbox" checked="checked" class="checkbox" />

    <fieldset class="fieldset bg-base-200 border-base-300 rounded-box w-xs border p-4">
    <legend class="fieldset-legend">Page details</legend>

    <label class="label">Title</label>
    <input type="text" class="input" placeholder="My awesome page" />

    <label class="label">Slug</label>
    <input type="text" class="input" placeholder="my-awesome-page" />

    <label class="label">Author</label>
    <input type="text" class="input" placeholder="Name" />
    </fieldset>

    <fieldset class="fieldset bg-base-200 border-base-300 rounded-box w-xs border p-4">
    <legend class="fieldset-legend">Login</legend>

    <label class="label">Email</label>
    <input type="email" class="input" placeholder="Email" />

    <label class="label">Password</label>
    <input type="password" class="input" placeholder="Password" />

    <button class="btn btn-neutral mt-4">Login</button>
    </fieldset>

    <fieldset class="fieldset">
    <legend class="fieldset-legend">Pick a file</legend>
    <input type="file" class="file-input" />
    <label class="label">Max size 2MB</label>
    </fieldset>

    <input type="file" class="file-input file-input-primary" />
    
    <br><br>
    <label class="select">
    <span class="label">Type</span>
    <select>
        <option>Personal</option>
        <option>Business</option>
    </select>
    </label>

    <label class="input">
    <span class="label">Publish date</span>
    <input type="date" />
    </label>

    <label class="floating-label">
    <span>Your Email</span>
    <input type="text" placeholder="mail@site.com" class="input input-md" />
    </label>

    <input type="radio" name="radio-1" class="radio" checked="checked" />
    <input type="radio" name="radio-1" class="radio" />

    <select class="select">
    <option disabled selected>Pick a color</option>
    <option>Crimson</option>
    <option>Amber</option>
    <option>Velvet</option>
    </select>


    <input type="text" placeholder="Primary" class="input input-primary" />
    
    <fieldset class="fieldset">
    <legend class="fieldset-legend">Your bio</legend>
    <textarea class="textarea h-24" placeholder="Bio"></textarea>
    <div class="label">Optional</div>
    </fieldset>

    <div class="toast toast-end">
    <div class="alert alert-info">
        <span>New mail arrived.</span>
    </div>
    <div class="alert alert-success">
        <span>Message sent successfully.</span>
    </div>
    </div>

    </main>
  </div>

  <!-- ================= SIDEBAR ================= -->
  <div class="drawer-side">
    <label for="admin-drawer" class="drawer-overlay"></label>

    <aside class="w-64 bg-base-200 min-h-full p-4">
      <h2 class="text-xl font-bold mb-6">Menu</h2>

      <ul class="menu gap-1">
        <li>
          <a class="active">
            📊 Dashboard
          </a>
        </li>
        <li>
          <a>
            👤 Users
          </a>
        </li>
        <li>
          <details open>
            <summary>📦 Master Data</summary>
            <ul>
              <li><a>Pasien</a></li>
              <li><a>Dokter</a></li>
              <li><a>Poli</a></li>
            </ul>
          </details>
        </li>
        <li>
          <a>
            📄 Laporan
          </a>
        </li>
        <li class="mt-4">
          <a class="text-error">
            🚪 Logout
          </a>
        </li>
      </ul>
    </aside>
  </div>
</div>


