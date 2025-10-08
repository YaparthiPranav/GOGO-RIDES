<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>GOGO RIDES - Full Application</title>

    <link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css"/>
    <script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>

    <style>
        /* --- General Styles --- */
        body { font-family: Arial, sans-serif; margin: 0; background-color: #f4f4f9; color: #333; display: flex; flex-direction: column; min-height: 100vh; }
        .hidden { display: none !important; }

        /* --- Ride Page Styles --- */
        #ride-page header { width: 100%; box-sizing: border-box; }
        #ride-page header { background-color: #0052D4; color: white; padding: 1rem 2rem; display: flex; justify-content: space-between; align-items: center; }
        #ride-page header h1 { margin: 0; }
        #ride-page header nav a { color: white; text-decoration: none; margin-left: 20px; }
        #ride-page main { flex: 1; display: flex; flex-wrap: wrap; padding: 2rem; gap: 2rem; }
        .map-container { flex: 2; min-width: 300px; }
        .booking-container { flex: 1; min-width: 300px; background: white; padding: 2rem; border-radius: 8px; box-shadow: 0 4px 8px rgba(0,0,0,0.1); }
        #map { width: 100%; height: 500px; border-radius: 8px; border: 1px solid #ccc; }
        .form-group { margin-bottom: 1.5rem; }
        .form-group label { display: block; margin-bottom: 0.5rem; font-weight: bold; }
        .form-group input { width: 100%; padding: 10px; border: 1px solid #ccc; border-radius: 4px; box-sizing: border-box; }
        .cta-button { width: 100%; padding: 15px; background-color: #0052D4; color: white; border: none; border-radius: 4px; font-size: 1rem; cursor: pointer; transition: background-color 0.3s; }
        .cta-button:hover { background-color: #003aa8; }
        .cta-button:disabled { background-color: #a0a0a0; cursor: not-allowed; }
        .status-panel { margin-top: 2rem; padding: 1rem; background-color: #f9f9f9; border-left: 4px solid #0052D4; }
        .cancel-button { background-color: #dc3545; margin-top: 1rem; }
        .cancel-button:hover { background-color: #c82333; }
        #ride-otp { font-weight: bold; color: #d9534f; font-size: 1.2rem; letter-spacing: 2px; }
        
        /* --- Payment & Feedback Page Styles --- */
        #payment-page { display: flex; flex-direction: column; align-items: center; width: 100%; }
        #payment-page header { width: 100%; background-color: #0052D4; color: white; padding: 1rem 2rem; box-sizing: border-box; }
        #payment-page header h1 { margin: 0; text-align: center; }
        .payment-container { background: white; padding: 2rem; border-radius: 8px; box-shadow: 0 4px 8px rgba(0,0,0,0.1); margin-top: 3rem; text-align: center; max-width: 400px; width: 90%; }
        .fare-display { font-size: 2.5rem; color: #0052D4; margin: 1rem 0; }
        .fare-display span { font-weight: bold; }
        .payment-options { display: flex; gap: 1rem; margin-top: 2rem; }
        .option { flex: 1; padding: 1rem; border: 1px solid #ccc; border-radius: 8px; cursor: pointer; transition: all 0.2s; }
        .option:hover { border-color: #0052D4; background-color: #f0f6ff; }
        .option-icon { font-size: 2rem; }
        .confirmation { margin-top: 2rem; padding: 1rem; background-color: #e6ffed; border-left: 4px solid #28a745; text-align: left; }
        #new-ride-btn { background-color: #28a745; margin-top: 1rem; }
        
        /* --- Feedback & Rating Styles --- */
        #feedback-section { margin-top: 2rem; border-top: 1px solid #eee; padding-top: 1.5rem; }
        .star-rating { cursor: pointer; font-size: 2.5rem; color: #ccc; }
        .star-rating span:hover, .star-rating span.selected { color: #ffc107; }
        #feedback-text { width: 100%; min-height: 80px; margin-top: 1rem; padding: 10px; border-radius: 4px; border: 1px solid #ccc; box-sizing: border-box; }
        #submit-feedback-btn { margin-top: 1rem; }

        /* --- OTP Modal Styles --- */
        .modal-overlay { position: fixed; top: 0; left: 0; width: 100%; height: 100%; background-color: rgba(0, 0, 0, 0.6); display: flex; justify-content: center; align-items: center; z-index: 1000; }
        .modal-content { background: white; padding: 2rem; border-radius: 8px; text-align: center; box-shadow: 0 5px 15px rgba(0,0,0,0.3); }
        #otp-input { text-align: center; font-size: 1.5rem; letter-spacing: 8px; max-width: 150px; margin: 1rem 0; }
        .error-text { color: #dc3545; font-size: 0.9rem; }

        /* --- "Proceed to Payment" Button Style --- */
        #proceed-to-payment-btn { background-color: #28a745; margin-top: 1rem; }
        #proceed-to-payment-btn:hover { background-color: #218838; }
    </style>
</head>
<body>

    <div id="ride-page">
        <header>
            <h1>GOGO RIDES</h1>
            <nav><a href="#">My Profile</a><a href="#">Ride History</a></nav>
        </header>
        <main>
            <div class="map-container"><div id="map"></div></div>
            <div class="booking-container">
                <h2>Book Your Ride</h2>
                <form id="ride-form">
                    <div class="form-group">
                        <label for="pickup-location">Pickup Location</label>
                        <input type="text" id="pickup-location" value="India Gate, Delhi" required>
                    </div>
                    <div class="form-group">
                        <label for="destination">Destination</label>
                        <input type="text" id="destination" value="Red Fort, Delhi" required>
                    </div>
                    <button type="submit" class="cta-button" id="find-ride-btn">Find a Ride</button>
                </form>
                <div id="ride-status" class="status-panel">
                    <h3>Ride Status</h3>
                    <p id="status-message">Please enter your locations to find a ride.</p>
                    <div id="driver-info" class="hidden">
                        <p><strong>Driver:</strong> <span id="driver-name"></span></p>
                        <p><strong>Vehicle:</strong> <span id="driver-vehicle"></span></p>
                        <p><strong>Distance:</strong> <span id="ride-distance"></span> km</p>
                        <p><strong>OTP:</strong> <span id="ride-otp"></span></p>
                    </div>
                </div>
                <button id="cancel-ride-btn" class="cta-button cancel-button hidden">Cancel Ride</button>
                <button id="proceed-to-payment-btn" class="cta-button hidden">Proceed to Payment</button>
            </div>
        </main>
        </div>

    <div id="payment-page" class="hidden">
        <header><h1>Complete Your Payment</h1></header>
        <div class="payment-container">
            <h2>Amount Due</h2>
            <div class="fare-display">₹<span id="fare-amount">0</span></div>
            <div id="payment-choices">
                <p>Please select a payment method:</p>
                <div class="payment-options">
                    <div class="option" id="upi-option"><div class="option-icon">💳</div><div>Pay with UPI</div></div>
                    <div class="option" id="cash-option"><div class="option-icon">💵</div><div>Pay with Cash</div></div>
                </div>
            </div>
            <div id="upi-qr-code" class="hidden">
                <p>Scan the QR code to pay</p>
                <img src="https://api.qrserver.com/v1/create-qr-code/?size=150x150&data=Example" alt="UPI QR Code">
            </div>
            <div id="confirmation-message" class="confirmation hidden"></div>
            <div id="feedback-section" class="hidden">
                <h3>Rate Your Ride</h3>
                <div class="star-rating" id="star-rating">
                    <span data-value="1">★</span><span data-value="2">★</span><span data-value="3">★</span><span data-value="4">★</span><span data-value="5">★</span>
                </div>
                <textarea id="feedback-text" placeholder="Leave a comment (optional)..."></textarea>
                <button id="submit-feedback-btn" class="cta-button">Submit Feedback</button>
            </div>
            <button id="new-ride-btn" class="cta-button hidden">Book Another Ride</button>
        </div>
    </div>

    <div id="otp-modal" class="modal-overlay hidden">
        <div class="modal-content">
            <h2>Enter OTP</h2>
            <p>Provide the OTP to your driver to start the trip.</p>
            <input type="text" id="otp-input" inputmode="numeric" pattern="\d{4}" maxlength="4">
            <button id="otp-submit-btn" class="cta-button">Start Trip</button>
            <p id="otp-error" class="error-text hidden">Invalid OTP. Please try again.</p>
        </div>
    </div>

    <script>
        document.addEventListener('DOMContentLoaded', () => {
            const ridePage = document.getElementById('ride-page');
            const paymentPage = document.getElementById('payment-page');
            const map = L.map('map').setView([20.5937, 78.9629], 5);
            L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', { attribution: '&copy; <a href="https://www.openstreetmap.org/copyright">OpenStreetMap</a>' }).addTo(map);

            const rideForm = document.getElementById('ride-form');
            const findRideBtn = document.getElementById('find-ride-btn');
            const cancelRideBtn = document.getElementById('cancel-ride-btn');
            const proceedToPaymentBtn = document.getElementById('proceed-to-payment-btn');
            const statusMessage = document.getElementById('status-message');
            const driverInfoDiv = document.getElementById('driver-info');
            const rideDistanceSpan = document.getElementById('ride-distance');
            const rideOtpSpan = document.getElementById('ride-otp');
            
            const otpModal = document.getElementById('otp-modal');
            const otpInput = document.getElementById('otp-input');
            const otpSubmitBtn = document.getElementById('otp-submit-btn');
            const otpError = document.getElementById('otp-error');
            
            const fareAmountSpan = document.getElementById('fare-amount');
            const upiOption = document.getElementById('upi-option');
            const cashOption = document.getElementById('cash-option');
            const paymentChoicesDiv = document.getElementById('payment-choices');
            const confirmationMessageDiv = document.getElementById('confirmation-message');
            const newRideBtn = document.getElementById('new-ride-btn');
            const upiQrCodeDiv = document.getElementById('upi-qr-code');
            const feedbackSection = document.getElementById('feedback-section');
            const starRatingContainer = document.getElementById('star-rating');
            const stars = starRatingContainer.querySelectorAll('span');
            const feedbackText = document.getElementById('feedback-text');
            const submitFeedbackBtn = document.getElementById('submit-feedback-btn');

            let mapLayers = L.layerGroup().addTo(map);
            let trackingInterval = null;
            let currentRating = 0;
            let rideOTP = null;
            let finalFare = 0;
            const carIcon = L.icon({ iconUrl: 'https://img.icons8.com/ios-filled/50/000000/car.png', iconSize: [35, 35] });

            rideForm.addEventListener('submit', handleRideRequest);
            cancelRideBtn.addEventListener('click', handleCancelRide);
            proceedToPaymentBtn.addEventListener('click', () => showPaymentPage(finalFare));
            otpSubmitBtn.addEventListener('click', handleOtpVerification);
            newRideBtn.addEventListener('click', handleNewRide);
            upiOption.addEventListener('click', handleUpiPayment);
            cashOption.addEventListener('click', handleCashPayment);
            starRatingContainer.addEventListener('click', handleStarClick);
            starRatingContainer.addEventListener('mouseover', handleStarHover);
            starRatingContainer.addEventListener('mouseout', handleStarMouseOut);
            submitFeedbackBtn.addEventListener('click', handleSubmitFeedback);

            async function handleRideRequest(event) {
                event.preventDefault();
                resetRideState();
                findRideBtn.disabled = true;
                statusMessage.textContent = 'Finding your locations... 🗺️';
                try {
                    const pickupText = document.getElementById('pickup-location').value;
                    const destinationText = document.getElementById('destination').value;
                    statusMessage.textContent = 'Geocoding addresses...';
                    const pickupCoords = await geocodeAddress(pickupText);
                    const destinationCoords = await geocodeAddress(destinationText);
                    L.marker(pickupCoords).addTo(mapLayers).bindPopup("<b>Pickup</b>");
                    L.marker(destinationCoords).addTo(mapLayers).bindPopup("<b>Destination</b>");
                    statusMessage.textContent = 'Calculating route... 🚗💨';
                    const routeData = await getRoute(pickupCoords, destinationCoords);
                    const routeCoords = routeData.coordinates;
                    const distanceInKm = (routeData.distance / 1000).toFixed(1);
                    const routePolyline = L.polyline(routeCoords, { color: 'blue' }).addTo(mapLayers);
                    map.fitBounds(routePolyline.getBounds());
                    
                    rideOTP = generateOTP();

                    statusMessage.textContent = 'Driver is on the way!';
                    driverInfoDiv.classList.remove('hidden');
                    driverInfoDiv.querySelector('#driver-name').textContent = 'Ravi Kumar';
                    driverInfoDiv.querySelector('#driver-vehicle').textContent = 'Maruti Dzire - DL 3C 4321';
                    rideDistanceSpan.textContent = distanceInKm;
                    rideOtpSpan.textContent = rideOTP;
                    cancelRideBtn.classList.remove('hidden');
                    animateCarOnRoute(routeCoords);
                } catch (error) {
                    statusMessage.textContent = `Error: ${error.message}`;
                    findRideBtn.disabled = false;
                }
            }
            
            function handleOtpVerification() {
                otpError.classList.add('hidden');
                if (otpInput.value === rideOTP) {
                    otpModal.classList.add('hidden');
                    statusMessage.textContent = 'Trip in progress... Enjoy your ride!';
                    rideOtpSpan.parentElement.classList.add('hidden'); 
                } else {
                    otpError.classList.remove('hidden');
                    otpInput.value = '';
                }
            }

            function animateCarOnRoute(route) {
                let currentIndex = 0;
                const carMarker = L.marker(route[0], { icon: carIcon }).addTo(mapLayers);
                const totalAnimationTime = 20000;
                const intervalDuration = totalAnimationTime / route.length;

                setTimeout(() => {
                    if (trackingInterval) otpModal.classList.remove('hidden');
                }, 7000);

                trackingInterval = setInterval(() => {
                    if (currentIndex < route.length - 1) {
                        currentIndex++;
                        carMarker.setLatLng(route[currentIndex]);
                        map.panTo(route[currentIndex], { animate: true, duration: 0.5 });
                    } else {
                        clearInterval(trackingInterval);
                        trackingInterval = null;
                        statusMessage.textContent = 'You have arrived at your destination! ✅';
                        cancelRideBtn.classList.add('hidden');
                        proceedToPaymentBtn.classList.remove('hidden');
                        finalFare = Math.ceil(route.length * 2.5);
                    }
                }, intervalDuration);
            }
            
            function generateOTP() {
                return Math.floor(1000 + Math.random() * 9000).toString();
            }

            function showPaymentPage(fare) {
                ridePage.classList.add('hidden');
                paymentPage.classList.remove('hidden');
                fareAmountSpan.textContent = fare;
            }

            function resetRideState() {
                mapLayers.clearLayers();
                driverInfoDiv.classList.add('hidden');
                cancelRideBtn.classList.add('hidden');
                proceedToPaymentBtn.classList.add('hidden');
                findRideBtn.disabled = false;
                statusMessage.textContent = 'Please enter your locations to find a ride.';
                rideDistanceSpan.textContent = '';
                rideOtpSpan.textContent = '';
                rideOtpSpan.parentElement.classList.remove('hidden');
                otpModal.classList.add('hidden');
                otpInput.value = '';
                otpError.classList.add('hidden');
                finalFare = 0;
            }
            
            async function getRoute(start, end) {
                const url = `https://router.project-osrm.org/route/v1/driving/${start.lon},${start.lat};${end.lon},${end.lat}?overview=full&geometries=geojson`;
                const response = await fetch(url);
                const data = await response.json();
                if (data.routes && data.routes.length > 0) {
                    const route = data.routes[0];
                    const coordinates = route.geometry.coordinates.map(p => ({ lat: p[1], lon: p[0] }));
                    return { coordinates: coordinates, distance: route.distance }; 
                } else { throw new Error("Could not calculate a route."); }
            }
            function handleCancelRide() {
                if (trackingInterval) { clearInterval(trackingInterval); trackingInterval = null; }
                resetRideState();
                statusMessage.textContent = 'Ride has been cancelled.';
            }
            function handleUpiPayment() {
                paymentChoicesDiv.classList.add('hidden');
                upiQrCodeDiv.classList.remove('hidden');
                setTimeout(() => { upiQrCodeDiv.classList.add('hidden'); showFeedbackForm('✅ Payment Successful!'); }, 3000);
            }
            function handleCashPayment() {
                paymentChoicesDiv.classList.add('hidden');
                showFeedbackForm('✅ The driver will collect the cash amount.');
            }
            function showFeedbackForm(message) {
                confirmationMessageDiv.textContent = message;
                confirmationMessageDiv.classList.remove('hidden');
                feedbackSection.classList.remove('hidden');
            }
            function handleStarClick(e) { currentRating = e.target.dataset.value; updateStars(currentRating); }
            function handleStarHover(e) { if (e.target.tagName === 'SPAN') updateStars(e.target.dataset.value); }
            function handleStarMouseOut() { updateStars(currentRating); }
            function updateStars(rating) { stars.forEach(star => { star.classList.toggle('selected', star.dataset.value <= rating); }); }
            function handleSubmitFeedback() {
                const comment = feedbackText.value;
                console.log(`Feedback Submitted: Rating: ${currentRating} stars, Comment: "${comment}"`);
                feedbackSection.classList.add('hidden');
                confirmationMessageDiv.textContent = 'Thank you for your feedback! 🙏';
                newRideBtn.classList.remove('hidden');
            }
            function handleNewRide() {
                paymentPage.classList.add('hidden');
                ridePage.classList.remove('hidden');
                resetRideState();
                resetPaymentState();
            }
            function resetPaymentState() {
                paymentChoicesDiv.classList.remove('hidden');
                confirmationMessageDiv.classList.add('hidden');
                newRideBtn.classList.add('hidden');
                upiQrCodeDiv.classList.add('hidden');
                feedbackSection.classList.add('hidden');
                feedbackText.value = '';
                currentRating = 0;
                updateStars(0);
            }
            async function geocodeAddress(address) {
                const url = `https://nominatim.openstreetmap.org/search?format=json&q=${encodeURIComponent(address)}`;
                const response = await fetch(url);
                const data = await response.json();
                if (data && data.length > 0) return { lat: parseFloat(data[0].lat), lon: parseFloat(data[0].lon) };
                else throw new Error(`Could not find location: ${address}`);
            }
        });
    </script>
</body>
</html>
