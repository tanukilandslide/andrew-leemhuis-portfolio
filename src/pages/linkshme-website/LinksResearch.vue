<template>
  <NavBar />
  <main class="bg-linkshmewebsite">
    <div class="w-screen flex flex-col sticky">
      <div
        :class="
          windowScroll.isScrolling.value
            ? ` h-full w-screen absolute left-0 top-0 z-0 bg-[url(@/assets/links-hme/00_medical_pattern.png)] opacity-50 duration-1000 pointer-events-none transition-opacity`
            : `h-full w-screen absolute left-0 top-0 z-0 bg-[url(@/assets/links-hme/00_medical_pattern.png)] opacity-0 duration-1000 pointer-events-none transition-opacity `
        "
      ></div>

      <div class="z-1 max-w-245 mx-auto">
        <Banner />
        <Box class="">
          <div class="">
            <h1>Research</h1>
            <p>
              Being new to the Home Medical Equipment (HME) industry, I knew it was critical to
              understand the needs of the stakeholders. I began interviewing key decision makers to
              understand what message our website needed to convey.
            </p>

            <p>
              It was difficult pulling key members from their duties, but after interviewing a
              customer service manager, a billing manager, a vice president, an HR manager, a
              trainer, and the IT administrator, I felt I had a solid foundation of information
              about the company.
            </p>

            <h2>Research Findings</h2>

            <p>
              After completing all interviews, it was time to compile the info. I created an
              affinity diagram by writing out my notes on sticky notes and grouping on a white
              board. Groups with greater numbers of sticky notes indicated themes that should be
              addressed on the website.
            </p>
          </div>
          <img
            src="@/assets/links-hme/03_affinity_diagram.jpg"
            alt="Whiteboard with copious amounts of sticky notes arranged in an affinity diagram"
            class=""
          />
        </Box>

        <Box>
          <h2>Personas</h2>

          <p>
            Once the key themes were determined, I was able to create 3 distinct personas. These
            personas were the main parties who would ultimately determine what software would manage
            their shipments to customers, billing of customer insurance, and inventory.
          </p>
        </Box>

        <Box :style="'mb-5 flex flex-col '">
          <img
            src="@/assets/links-hme/04_craig.jpg"
            class="sm:w-1/3 rounded-none sm:rounded-md"
            alt="CEO of the company, Craig, sitting in a business suit, looking attentive to customer's needs"
          />
          <div class="flex w-full justify-end">
            <div class="bg-white w-full sm:w-2/3 p-5 rounded-none sm:rounded-md">
              <h1 class="persona_h1">Craig (53): Primary Persona</h1>

              <h2>Owner</h2>

              <p>
                Craig helps with a little bit of everything around the company. He makes sure that
                patients get their medical supplies on time regardless of cost. He still wants to
                balance the budget and make sure employees feel enabled. Since he has little
                interaction with the software, he will listen to his employees for their
                recomendations.
              </p>

              <h2>Needs</h2>

              <p>
                Software needs to be cost-effective and compliant with applicable laws. It must also
                be viable in the long term (5-10 years).
              </p>

              <h2>Nice to Haves</h2>

              <ul>
                <li>Functionality across branches of company</li>

                <li>Software flexibility with company structure</li>
              </ul>

              <h2>Other Considerations</h2>

              <ul>
                <li>Has final say on which software to use</li>

                <li>Is concerned about cost and loss of efficiency during conversion</li>

                <li>
                  Is primarily concerned with keeping the company running, not the small details
                </li>
              </ul>
            </div>
          </div>
        </Box>

        <Box :style="'mb-5 flex flex-col'">
          <img
            src="@/assets/links-hme/05_kaitlin.jpg"
            class="sm:w-1/3 rounded-none sm:rounded-md"
            alt="A portrait of Kaitlin, a customer service respresentative"
          />

          <div class="flex w-full justify-end">
            <div class="bg-white w-full sm:w-2/3 p-5 rounded-none sm:rounded-md">
              <h1 class="persona_h1">Kaitlin (31): Secondary Persona</h1>

              <h2>Customer Service Representative</h2>

              <p>
                Kaitlin enjoys working directly with customers. Her biggest challenge is working
                with insurance companies and with software that is inflexible to internal processes.
                She works closely with the billing team and guides other customer service reps with
                the software.
              </p>

              <h2>Needs</h2>

              <ul>
                <li>Needs to try software before buying</li>

                <li>Needs access to date in all situations</li>

                <li>Accurate billing</li>

                <li>Needs software to be flexible</li>
              </ul>

              <h2>Nice to Haves</h2>

              <ul>
                <li>Other CSRs to be held accountable by the software</li>

                <li>Quick printing</li>
              </ul>

              <h2>Other Considerations</h2>

              <ul>
                <li>Time is important while entering data</li>

                <li>Will be a key voice after demoing software</li>
              </ul>
            </div>
          </div>
        </Box>

        <Box :style="'mb-5 flex flex-col sticky top-5'">
          <img
            src="@/assets/links-hme/06_frank.jpg"
            class="sm:w-1/3 rounded-none sm:rounded-md"
            alt="Frank, the compliance officer, seen training employees in front of a white board."
          />

          <div class="flex w-full justify-end">
            <div class="bg-white w-full sm:w-2/3 p-5 rounded-none sm:rounded-md">
              <h1 class="persona_h1">Frank (35)</h1>

              <h2>Trainer/Compliance</h2>

              <p>
                Frank runs all educational programs. He is comfortable with the software, but not a
                pro. He works directly with the billing and customer service departments and loves
                making people's jobs easier. He combats damaging policies and works closely with
                case managers.
              </p>

              <h2>Needs</h2>

              <ul>
                <li>Easily printable reports</li>

                <li>To be able to find support for training purposes</li>
              </ul>

              <h2>Nice to Haves</h2>

              <ul>
                <li>Software Flexibility</li>
              </ul>

              <h2>Other Considerations</h2>

              <ul>
                <li>Prints lots of information</li>

                <li>Not a power user</li>

                <li>Opinion will be considered when demoing software</li>
              </ul>
            </div>
          </div>
        </Box>

        <div class="m-auto w-fit flex gap-5 pb-5">
          <RouterLink to="/linkshme-website" class="no-underline">
            <h2
              class="border border-linkshmewebsite-navbar rounded-full my-auto hover:bg-linkshmewebsite-navbar no-underline text-linkshmewebsite-navbar hover:text-white px-4 pt-2 pb-3"
            >
              Overview
            </h2>
          </RouterLink>

          <RouterLink to="/" class="no-underline">
            <h2
              class="border border-linkshmewebsite-navbar rounded-full my-auto hover:bg-linkshmewebsite-navbar no-underline text-linkshmewebsite-navbar hover:text-white px-4 pt-2 pb-3"
            >
              Home
            </h2>
          </RouterLink>

          <RouterLink to="/linkshme-website/concept-development" class="no-underline">
            <h2
              class="border border-linkshmewebsite-navbar rounded-full my-auto hover:bg-linkshmewebsite-navbar no-underline text-linkshmewebsite-navbar hover:text-white px-4 pt-2 pb-3"
            >
              Concept Development
            </h2>
          </RouterLink>
        </div>
      </div>
    </div>
  </main>
</template>

<script setup>
import Banner from './components/LinksBanner.vue/'
import Box from '@/components/Box.vue'
import NavBar from '@/components/NavBar.vue'

import { useStyleStore } from '@/stores/styles'
import { useWindowScroll } from '@vueuse/core'

const windowScroll = useWindowScroll()

const store = useStyleStore()

document.documentElement.style.backgroundColor = '#e2f4fa'

store.setNavbarColor('linkshmewebsite-navbar')
store.setBackgroundColor('linkshmewebsite')
</script>
