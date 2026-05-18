const videos = Array.from({ length: 1000 }, (_, index) => ({
  id: index + 1,
  title: `Trending Video ${index + 1}`,
  category: ["Movies", "Gaming", "Music", "Technology", "Travel"][
    index % 5
  ],
  video:
    index % 2 === 0
      ? "https://www.w3schools.com/html/mov_bbb.mp4"
      : "https://www.w3schools.com/html/movie.mp4",
  thumbnail: `https://picsum.photos/seed/video-${index + 1}/800/500`,
  views: `${Math.floor(Math.random() * 9 + 1)}.${Math.floor(
    Math.random() * 9
  )}M views`,
  duration: `${String(Math.floor(Math.random() * 59)).padStart(
    2,
    "0"
  )}:${String(Math.floor(Math.random() * 59)).padStart(2, "0")}`,
}))

const videoGrid = document.getElementById("videoGrid")
const pagination = document.getElementById("pagination")
const searchInput = document.getElementById("searchInput")
const categoryContainer = document.getElementById("categories")
const mainVideo = document.getElementById("mainVideo")
const videoTitle = document.getElementById("videoTitle")
const videoViews = document.getElementById("videoViews")

const categories = [
  "All",
  "Movies",
  "Gaming",
  "Music",
  "Technology",
  "Travel",
]

let currentPage = 1
let selectedCategory = "All"
let filteredVideos = [...videos]

const videosPerPage = 12

function loadAds() {
  const ads = [
    "https://consumptionbackwardsentiments.com/88/b0/d5/88b0d520ba8ee78e027a311e684bc15e.js",
    "https://consumptionbackwardsentiments.com/39/bf/36/39bf368c5404d5916bdf05f07db62f9b.js",
    "https://consumptionbackwardsentiments.com/93/41/c6/9341c6617814b0229fa426ed6272b853.js",
  ]

  ads.forEach((src) => {
    const script = document.createElement("script")
    script.src = src
    script.async = true
    document.body.appendChild(script)
  })
}

function renderCategories() {
  categoryContainer.innerHTML = ""

  categories.forEach((category) => {
    const button = document.createElement("button")

    button.innerText = category

    button.className =
      selectedCategory === category
        ? "category-btn active"
        : "category-btn"

    button.onclick = () => {
      selectedCategory = category
      currentPage = 1
      filterVideos()
    }

    categoryContainer.appendChild(button)
  })
}

function filterVideos() {
  const keyword = searchInput.value.toLowerCase()

  filteredVideos = videos.filter((video) => {
    const searchMatch = video.title
      .toLowerCase()
      .includes(keyword)

    const categoryMatch =
      selectedCategory === "All" ||
      video.category === selectedCategory

    return searchMatch && categoryMatch
  })

  renderVideos()
}

function renderVideos() {
  videoGrid.innerHTML = ""

  const start = (currentPage - 1) * videosPerPage
  const end = start + videosPerPage

  const pageVideos = filteredVideos.slice(start, end)

  pageVideos.forEach((video) => {
    const card = document.createElement("div")

    card.className = "video-card"

    card.innerHTML = `
      <div class="thumbnail-wrapper">
        <img src="${video.thumbnail}" class="thumbnail">
        <span class="duration">${video.duration}</span>
      </div>

      <div class="video-content">
        <div class="video-meta">
          <span class="video-category">${video.category}</span>
          <span class="video-views">${video.views}</span>
        </div>

        <h3>${video.title}</h3>

        <button class="play-btn">
          ▶ Play Video
        </button>
      </div>
    `

    card.querySelector(".play-btn").onclick = () => {
      window.open(
        "https://consumptionbackwardsentiments.com",
        "_blank"
      )

      mainVideo.src = video.video
      mainVideo.play()

      videoTitle.innerText = video.title
      videoViews.innerText = video.views

      window.scrollTo({
        top: 0,
        behavior: "smooth",
      })
    }

    videoGrid.appendChild(card)
  })

  renderPagination()
}

function renderPagination() {
  pagination.innerHTML = ""

  const totalPages = Math.ceil(
    filteredVideos.length / videosPerPage
  )

  for (let i = 1; i <= totalPages; i++) {
    const button = document.createElement("button")

    button.innerText = i

    button.className =
      currentPage === i
        ? "pagination-btn active"
        : "pagination-btn"

    button.onclick = () => {
      currentPage = i

      renderVideos()

      window.scrollTo({
        top: 0,
        behavior: "smooth",
      })
    }

    pagination.appendChild(button)
  }
}

searchInput.addEventListener("input", () => {
  currentPage = 1
  filterVideos()
})

function initPlayer() {
  const firstVideo = videos[0]

  mainVideo.src = firstVideo.video
  videoTitle.innerText = firstVideo.title
  videoViews.innerText = firstVideo.views
}

function initWebsite() {
  loadAds()
  renderCategories()
  initPlayer()
  filterVideos()
}

initWebsite()
