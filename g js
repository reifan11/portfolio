document.addEventListener('DOMContentLoaded', function() {
    // Typing effect for hero section
    const typingText = document.querySelector('.typing-text');
    const tagline = document.querySelector('.tagline');
    const taglines = [
        "I'm a Backend Developer",
        "I'm a Full-Stack Developer",
        "I'm a UI/UX Enthusiast",
        "I'm a Problem Solver"
    ];
    let currentTaglineIndex = 0;
    let currentCharIndex = 0;
    let isDeleting = false;

    function typeEffect() {
        const currentTagline = taglines[currentTaglineIndex];
        
        if (isDeleting) {
            tagline.textContent = currentTagline.substring(0, currentCharIndex - 1);
            currentCharIndex--;
        } else {
            tagline.textContent = currentTagline.substring(0, currentCharIndex + 1);
            currentCharIndex++;
        }

        // Check if typing is complete
        if (!isDeleting && currentCharIndex === currentTagline.length) {
            isDeleting = true;
            setTimeout(typeEffect, 2000); // Pause before deleting
        } else if (isDeleting && currentCharIndex === 0) {
            isDeleting = false;
            currentTaglineIndex = (currentTaglineIndex + 1) % taglines.length;
            setTimeout(typeEffect, 500); // Short pause before next word
        } else {
            setTimeout(typeEffect, isDeleting ? 50 : 100);
        }
    }

    // Start typing effect
    typeEffect();

    // Smooth scrolling for navigation links
    document.querySelectorAll('.nav-links a').forEach(link => {
        link.addEventListener('click', function(e) {
            e.preventDefault();
            const targetId = this.getAttribute('href');
            const targetSection = document.querySelector(targetId);
            
            window.scrollTo({
                top: targetSection.offsetTop - 80,
                behavior: 'smooth'
            });

            // Update active nav link
            document.querySelectorAll('.nav-links a').forEach(navLink => {
                navLink.classList.remove('active');
            });
            this.classList.add('active');
        });
    });

    // Add active class to nav link when scrolling
    window.addEventListener('scroll', function() {
        const sections = document.querySelectorAll('section');
        const scrollPos = window.scrollY + 100;

        sections.forEach(section => {
            const sectionTop = section.offsetTop;
            const sectionHeight = section.offsetHeight;
            const sectionId = section.getAttribute('id');

            if (scrollPos >= sectionTop && scrollPos < sectionTop + sectionHeight) {
                document.querySelectorAll('.nav-links a').forEach(navLink => {
                    navLink.classList.remove('active');
                    if (navLink.getAttribute('href') === `#${sectionId}`) {
                        navLink.classList.add('active');
                    }
                });
            }
        });
    });

    // Contact form submission
    const contactForm = document.getElementById('contactForm');
    const notification = document.getElementById('notification');

    contactForm.addEventListener('submit', function(e) {
        e.preventDefault();
        
        // Show notification
        notification.classList.add('show');
        
        // Hide notification after 3 seconds
        setTimeout(() => {
            notification.classList.remove('show');
        }, 3000);

        // Reset form
        contactForm.reset();
    });

    // Let's Talk button animation
    document.querySelector('.btn-primary').addEventListener('mouseenter', function() {
        this.style.transform = 'scale(1.05)';
    });

    document.querySelector('.btn-primary').addEventListener('mouseleave', function() {
        this.style.transform = 'scale(1)';
    });

    // Stat boxes hover effect
    document.querySelectorAll('.stat-box').forEach(box => {
        box.addEventListener('mouseenter', function() {
            this.style.transform = 'translateY(-5px)';
        });
        
        box.addEventListener('mouseleave', function() {
            this.style.transform = 'translateY(0)';
        });
    });

    // Feature badges hover effect
    document.querySelectorAll('.badge').forEach(badge => {
        badge.addEventListener('mouseenter', function() {
            this.style.transform = 'translateX(-5px)';
        });
        
        badge.addEventListener('mouseleave', function() {
            this.style.transform = 'translateX(0)';
        });
    });

    // Download CV button click
    document.querySelector('.btn-secondary').addEventListener('click', function() {
        // Show temporary notification
        const tempNotification = document.createElement('div');
        tempNotification.innerHTML = '<i class="fas fa-info-circle"></i> CV download will be available soon!';
        tempNotification.style.position = 'fixed';
        tempNotification.style.top = '20px';
        tempNotification.style.right = '20px';
        tempNotification.style.backgroundColor = '#3498db';
        tempNotification.style.color = 'white';
        tempNotification.style.padding = '15px 20px';
        tempNotification.style.borderRadius = '10px';
        tempNotification.style.boxShadow = '0 5px 15px rgba(0, 0, 0, 0.3)';
        tempNotification.style.zIndex = '1001';
        tempNotification.style.transition = 'all 0.5s ease';
        tempNotification.style.transform = 'translateX(120%)';
        
        document.body.appendChild(tempNotification);
        
        // Animate in
        setTimeout(() => {
            tempNotification.style.transform = 'translateX(0)';
        }, 10);
        
        // Remove after 3 seconds
        setTimeout(() => {
            tempNotification.style.transform = 'translateX(120%)';
            setTimeout(() => {
                document.body.removeChild(tempNotification);
            }, 500);
        }, 3000);
    });

    // Social icons hover effect
    document.querySelectorAll('.social-icons a').forEach(icon => {
        icon.addEventListener('mouseenter', function() {
            this.style.transform = 'translateY(-5px)';
        });
        
        icon.addEventListener('mouseleave', function() {
            this.style.transform = 'translateY(0)';
        });
    });

    // Project cards hover effect
    document.querySelectorAll('.project-card').forEach(card => {
        card.addEventListener('mouseenter', function() {
            this.style.transform = 'translateY(-5px)';
        });
        
        card.addEventListener('mouseleave', function() {
            this.style.transform = 'translateY(0)';
        });
    });

    // Service cards hover effect
    document.querySelectorAll('.service-card').forEach(card => {
        card.addEventListener('mouseenter', function() {
            this.style.transform = 'translateY(-5px)';
        });
        
        card.addEventListener('mouseleave', function() {
            this.style.transform = 'translateY(0)';
        });
    });

    // Skill category hover effect
    document.querySelectorAll('.skill-category').forEach(category => {
        category.addEventListener('mouseenter', function() {
            this.style.transform = 'translateY(-5px)';
        });
        
        category.addEventListener('mouseleave', function() {
            this.style.transform = 'translateY(0)';
        });
    });
});