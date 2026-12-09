<template>
  <div>
    <!-- Bootstrap row and column classes for gender tipbox placement -->
    <div class="row">
      <div class="col-md-7">
        <div v-if="requestAgeRange">
          <RadioComponent
            :id="'child-age-range-' + index"
            v-model="ageRange"
            label="How old is your child?"
            :name="'child-age-range-' + index"
            :required="true"
            class-name="mt-3"
            :items="radioChildAgeOptions"
            @blur="handleBlurField(v$.ageRange)"
          />
          <div
            v-if="v$.ageRange.$dirty && v$.ageRange.required.$invalid"
            class="text-danger"
            aria-live="assertive"
          >
            Please indicate your child's age range.
          </div>
        </div>
        <InputComponent
          :id="'child-first-name-' + index"
          v-model="firstName"
          label="First name"
          class-name="mt-3"
          :maxlength="firstNameMaxLength"
          :required="true"
          :input-style="mediumStyles"
          @blur="handleBlurField(v$.firstName)"
        />
        <div
          v-if="v$.firstName.$dirty && v$.firstName.required.$invalid"
          class="text-danger"
          aria-live="assertive"
        >
          First name is required.
        </div>
        <div
          v-if="
            v$.firstName.$dirty &&
            !v$.firstName.required.$invalid &&
            v$.firstName.nameValidator.$invalid
          "
          class="text-danger"
          aria-live="assertive"
        >
          First name must begin with a letter and cannot include special characters except hyphens,
          periods, apostrophes and blank characters.
        </div>
        <InputComponent
          :id="'child-middle-name-' + index"
          v-model="middleName"
          label="Middle name (optional)"
          class-name="mt-3"
          :maxlength="middleNameMaxLength"
          :input-style="mediumStyles"
          @blur="handleBlurField(v$.middleName)"
        />
        <div
          v-if="v$.middleName.$dirty && v$.middleName.nameValidator.$invalid"
          class="text-danger"
          aria-live="assertive"
        >
          Middle name must begin with a letter and cannot include special characters except hyphens,
          periods, apostrophes and blank characters.
        </div>
        <InputComponent
          :id="'child-last-name-' + index"
          v-model="lastName"
          label="Last name"
          class-name="mt-3"
          :maxlength="lastNameMaxLength"
          :required="true"
          :input-style="mediumStyles"
          @blur="handleBlurField(v$.lastName)"
        />
        <div
          v-if="v$.lastName.$dirty && v$.lastName.required.$invalid"
          class="text-danger"
          aria-live="assertive"
        >
          Last name is required.
        </div>
        <div
          v-if="
            v$.lastName.$dirty &&
            !v$.lastName.required.$invalid &&
            v$.lastName.nameValidator.$invalid
          "
          class="text-danger"
          aria-live="assertive"
        >
          Last name must begin with a letter and cannot include special characters except hyphens,
          periods, apostrophes and blank characters.
        </div>
        <DateInput
          :id="'child-birth-date-' + index"
          v-model="birthDate"
          label="Birthdate"
          class-name="mt-3"
          :required="true"
          @blur="handleBlurField(v$.birthDate)"
          @process-date="handleProcessBirthdate($event)"
        />
        <div
          v-if="v$.birthDate.$dirty && v$.birthDate.required.$invalid"
          class="text-danger"
          aria-live="assertive"
        >
          Birthate is required.
        </div>
        <div
          v-if="v$.birthDate.$dirty && v$.birthDate.dateDataValidator.$invalid"
          class="text-danger"
          aria-live="assertive"
        >
          Invalid birthdate.
        </div>
        <div
          v-if="v$.birthDate.$dirty && v$.birthDate.distantPastValidator.$invalid"
          class="text-danger"
          aria-live="assertive"
        >
          Invalid birthdate.
        </div>
        <div
          v-if="
            v$.birthDate.$dirty &&
            !v$.birthDate.required.$invalid &&
            v$.birthDate.birthDatePastValidator.$invalid
          "
          class="text-danger"
          aria-live="assertive"
        >
          Birthdate cannot be in the future.
        </div>
        <div
          v-if="
            v$.birthDate.$dirty &&
            !v$.birthDate.required.$invalid &&
            !v$.birthDate.birthDatePastValidator.$invalid &&
            !v$.birthDate.distantPastValidator.$invalid &&
            v$.birthDate.birthDateYouthValidator.$invalid
          "
          class="text-danger"
          aria-live="assertive"
        >
          A child must be less than 19 years old.
        </div>
        <div
          v-if="
            v$.birthDate.$dirty &&
            !v$.birthDate.required.$invalid &&
            !v$.birthDate.birthDatePastValidator.$invalid &&
            v$.birthDate.birthDateStudentValidator.$invalid &&
            !v$.birthDate.distantPastValidator.$invalid
          "
          class="text-danger"
          aria-live="assertive"
        >
          A post-secondary student must be between 18 and 24 years.
        </div>
        <div v-if="requestPersonalHealthNumber">
          <PhnInput
            :id="'personal-health-number-' + index"
            v-model="personalHealthNumber"
            label="Personal Health Number (PHN)"
            class="mt-3"
            placeholder="1111 111 111"
            :input-style="smallStyles"
            :required="true"
            @blur="handleBlurField(v$.personalHealthNumber)"
          />
          <span class="field-description"> This number appears on the BC Services Card </span>
          <div
            v-if="v$.personalHealthNumber.$dirty && v$.personalHealthNumber.required.$invalid"
            class="text-danger"
            aria-live="assertive"
          >
            Personal Health Number is required.
          </div>
          <div
            v-if="
              v$.personalHealthNumber.$dirty &&
              (v$.personalHealthNumber.phnValidator.$invalid ||
                v$.personalHealthNumber.phnFirstDigitValidator.$invalid)
            "
            class="text-danger"
            aria-live="assertive"
          >
            Personal Health Number is not valid.
          </div>
          <div
            v-if="
              v$.personalHealthNumber.$dirty && v$.personalHealthNumber.uniquePHNValidator.$invalid
            "
            class="text-danger"
            aria-live="assertive"
          >
            This Personal Health Number (PHN) was already used for another family member. Please
            provide the PHN that is listed on the family member's PHN card/letter.
          </div>
        </div>
        <div v-if="requestGender">
          <RadioComponent
            :id="'child-gender-' + index"
            v-model="gender"
            label="Gender"
            :name="'child-gender-' + index"
            :required="true"
            class-name="mt-3"
            :items="radioGenderOptions"
            @blur="handleBlurField(v$.gender)"
          />
          <div
            v-if="v$.gender.$dirty && v$.gender.required.$invalid"
            class="text-danger"
            aria-live="assertive"
          >
            Please indicate your child's gender.
          </div>
        </div>
      </div>
      <div class="col-md-5 d-flex flex-column justify-content-between">
        <TipBox
          v-if="requestAgeRange"
          class="mb-3"
        >
          <p>Tip</p>
          <p>
            You can include your 18- to 24-year-old child on your MSP account if they are enrolled
            in full-time studies.
          </p>
          <p>
            If your child is 19 to 24 and not in full-time studies, they must apply separately for
            their own MSP coverage.
          </p>
          <p>
            If your child is 25 or older, they must apply separately for their own MSP coverage.
          </p>
        </TipBox>
        <TipBox v-if="requestGender">
          <p>Tip</p>
          <p>
            If the gender you select does not match the gender on your child's supporting
            document(s), they must submit an application for change of gender designation. For more
            information see
            <a
              href="https://www2.gov.bc.ca/gov/content/governments/government-id/bc-services-card/your-card/change-personal-information"
              target="_blank"
            >
              Change Your Personal Information
            </a>
            .
          </p>
        </TipBox>
      </div>
    </div>

    <div v-if="requestImmigrationStatus">
      <h2 class="mt-3">Child's status in Canada</h2>
      <p>
        You will need to upload documents to support your child's status in Canada. For arrivals
        through the Canada-Ukraine authorization for emergency travel (CUAET) program, please select
        'Temporary Permit Holder or Diplomat' from the menu below.
      </p>
      <hr />
      <div class="row">
        <div class="col-md-7">
          <SelectComponent
            :id="'child-status-' + index"
            v-model="status"
            :name="'child-status-' + index"
            label="Status in Canada"
            class="mt-3"
            default-option-label="Please select"
            :disable-placeholder="true"
            :required="true"
            :options="citizenshipStatusOptions"
            :input-style="mediumStyles"
            @blur="handleBlurField(v$.status)"
          />
          <div
            v-if="v$.status.$dirty && v$.status.required.$invalid"
            class="text-danger"
            aria-live="assertive"
          >
            Please select your child's status.
          </div>
          <div v-if="status && status == statusOptions.TemporaryResident">
            <p>
              If this child arrived recently in Canada and does not have a temporary permit, select
              "Visitor Permit" below and copies of the child's passport ID page and entry stamp or
              copies of other proof of entry (for example, flight itineraries or airline tickets).
            </p>
          </div>
          <div
            v-if="status === statusOptions.Citizen || status === statusOptions.PermanentResident"
          >
            <RadioComponent
              :id="'child-status-reason-' + index"
              v-model="statusReason"
              :name="'child-status-reason-' + index"
              label=""
              :required="true"
              :items="citizenshipStatusReasonOptions"
              @blur="handleBlurField(v$.statusReason)"
            />
            <div
              v-if="v$.statusReason.$dirty && v$.statusReason.required.$invalid"
              class="text-danger"
              aria-live="assertive"
            >
              This field is required.
            </div>
          </div>
          <div
            v-if="
              status === statusOptions.TemporaryResident && ageRange !== childAgeTypes.Child18To24
            "
          >
            <RadioComponent
              :id="'child-status-reason' + index"
              v-model="statusReason"
              :name="'child-status-reason' + index"
              label=""
              :required="true"
              :items="temporaryResidentStatusReasonOptions"
              @blur="handleBlurField(v$.statusReason)"
            />
            <div
              v-if="v$.statusReason.$dirty && v$.statusReason.required.$invalid"
              class="text-danger"
              aria-live="assertive"
            >
              This field is required.
            </div>
          </div>
          <div
            v-if="
              status === statusOptions.TemporaryResident && ageRange === childAgeTypes.Child18To24
            "
          >
            <RadioComponent
              :id="'child-status-reason' + index"
              v-model="statusReason"
              :name="'child-status-reason' + index"
              label=""
              :required="true"
              :items="overageChildTemporaryResidentStatusReasonOptions"
              @blur="handleBlurField(v$.statusReason)"
            />
            <div
              v-if="v$.statusReason.$dirty && v$.statusReason.required.$invalid"
              class="text-danger"
              aria-live="assertive"
            >
              This field is required.
            </div>
          </div>
        </div>
        <div
          v-if="status === statusOptions.TemporaryResident"
          class="col-md-5 d-flex align-items-end"
        >
          <SampleDocTipBox />
        </div>
      </div>
      <div
        v-if="statusReason !== null && statusReason !== undefined"
        class="mt-3"
      >
        <h2>Documents</h2>
        <div v-if="status === statusOptions.Citizen">
          <p>Provide a copy of an accepted document that shows your child's status in Canada.</p>
          <p>
            If your are submitting
            <strong> a birth certificate with an Indigenous language name, </strong>
            please also provide a copy of the letter
            <strong>
              issued by the Vital Statistics Agency confirming your associated alternate spelling.
            </strong>
            Both documents are required to support your child's status in Canada.
          </p>
          <p>
            If their name is different from the name on the document, you must also upload a copy of
            a name change certificate that shows their full legal name.
          </p>
        </div>
        <div v-else>
          <p>
            Provide a copy of an accepted document that shows your child’s status in Canada. If
            their name is different from the name on the document, you must also upload a copy of a
            name change certificate that shows their full legal name.
          </p>
        </div>
        <hr />
        <SelectComponent
          :id="'citizen-support-document-type-' + index"
          v-model="citizenshipSupportDocumentType"
          label="Document type"
          :name="'citizen-support-document-type-' + index"
          class="mb-3"
          default-option-label="Please select"
          :disable-placeholder="true"
          :required="true"
          :options="citizenshipSupportDocumentOptions"
          :input-style="mediumStyles"
          @blur="handleBlurField(v$.citizenshipSupportDocumentType)"
        />
        <div
          v-if="
            v$.citizenshipSupportDocumentType.$dirty &&
            v$.citizenshipSupportDocumentType.required.$invalid
          "
          class="text-danger"
          aria-live="assertive"
        >
          Document type is required.
        </div>
        <div
          v-if="
            citizenshipSupportDocumentType &&
            citizenshipSupportDocumentType == supportDocumentTypes.WorkPermit
          "
        >
          <p>
            If submitting a
            <span class="b">Working Holiday Permit (Case Type 58)</span>, you must also provide a
            letter of employment (issued by the employer) with the following details:
          </p>
          <ul>
            <li>
              Confirmation of employment for at least six consecutive months during the valid period
              of the permit.
            </li>
            <li>
              The number of hours worked per week (a minimum of 18 hours per week is required).
            </li>
            <li>The start and expected end dates of employment.</li>
          </ul>
          <p>
            If submitting a new or updated Working Holiday (case type 58) permit, the issue date on
            your letter of employment must fall within the period of the new or updated permit.
          </p>
        </div>
        <RadioComponent
          :id="'gender-matches-' + index"
          v-model="genderMatches"
          label="Does the document that shows your child's status in Canada match their selected gender designation?"
          :name="'gender-matches-' + index"
          class="mt-3"
          :required="true"
          :items="radioOptionsNoYes"
          @blur="handleBlurField(v$.genderMatches)"
        />
        <div
          v-if="v$.genderMatches.$dirty && v$.genderMatches.required.$invalid"
          class="text-danger"
          aria-live="assertive"
        >
          This field is required.
        </div>
        <div v-if="citizenshipSupportDocumentType && genderMatches">
          <h2>
            {{ citizenshipSupportDocumentType }}
            {{ genderMatches === "N" ? "and change of gender designation" : "" }}
          </h2>
          <hr />
          <div class="row">
            <div class="col-md-7">
              <FileUploader
                :id="'child-citizenship-support-documents-' + index"
                v-model="citizenshipSupportDocuments"
                :is-zoom-portal-enabled="true"
                modal-element-target="#modal-target"
                document-type="Child citizenship support documents"
                :description="citizenshipSupportDocumentType"
              />
              <div
                v-if="
                  v$.citizenshipSupportDocuments.$dirty &&
                  v$.citizenshipSupportDocuments.required.$invalid
                "
                class="text-danger"
                aria-live="assertive"
              >
                You must include documentation for your application.
              </div>
            </div>
            <div class="col-md-5">
              <SampleImageTipBox :document-type="citizenshipSamples" />
            </div>
          </div>
        </div>

        <div v-if="citizenshipSupportDocumentType && genderMatches">
          <RadioComponent
            :id="'name-change-' + index"
            v-model="isNameChanged"
            label="Is your child's name different from the name on their document?"
            :name="'name-change-' + index"
            class="mt-3 mb-3"
            :required="true"
            :items="radioOptionsNoYes"
            @blur="handleBlurField(v$.isNameChanged)"
          />
          <div
            v-if="v$.isNameChanged.$dirty && v$.isNameChanged.required.$invalid"
            class="text-danger"
            aria-live="assertive"
          >
            Please indicate if your child's name changed.
          </div>
        </div>
        <div
          v-if="isNameChanged === 'Y'"
          class="tabbed-section"
        >
          <h2>Additional Documents</h2>
          <p>
            Provide a copy of a name change certificate that shows your child's full legal name.
          </p>
          <div v-if="status === statusOptions.Citizen">
            <p>
              If you are submitting
              <strong> a change of name certificate with an Indigenous language name, </strong>
              please also provide a copy of the letter
              <strong>
                issued by the Vital Statistics Agency confirming your associated alternate spelling.
              </strong>
              Both documents are required to update your child's name correctly.
            </p>
          </div>
          <hr />
          <SelectComponent
            :id="'name-change-doc-type-' + index"
            v-model="nameChangeSupportDocumentType"
            label="Document type"
            :name="'name-change-doc-type-' + index"
            class="mb-3"
            default-option-label="Please select"
            :disable-placeholder="true"
            :required="true"
            :options="nameChangeSupportDocumentOptions"
            :input-style="mediumStyles"
            @blur="handleBlurField(v$.nameChangeSupportDocumentType)"
          />
          <div
            v-if="
              v$.nameChangeSupportDocumentType.$dirty &&
              v$.nameChangeSupportDocumentType.required.$invalid
            "
            class="text-danger"
            aria-live="assertive"
          >
            Document type is required.
          </div>
          <div v-if="nameChangeSupportDocumentType">
            <h2>{{ nameChangeSupportDocumentType }}</h2>
            <hr />
            <div class="row">
              <div class="col-md-7">
                <FileUploader
                  v-model="nameChangeSupportDocuments"
                  class="mb-3"
                  :is-zoom-portal-enabled="true"
                  modal-element-target="#modal-target"
                  document-type="Child name change support documents"
                  :description="nameChangeSupportDocumentType"
                />
                <div
                  v-if="
                    v$.nameChangeSupportDocuments.$dirty &&
                    v$.nameChangeSupportDocuments.required.$invalid
                  "
                  class="text-danger"
                  aria-live="assertive"
                >
                  You must include documentation for your application.
                </div>
              </div>
              <div class="col-md-5">
                <SampleImageTipBox :document-type="nameChangeSupportDocumentType" />
              </div>
            </div>
          </div>
        </div>
      </div>

      <div v-if="requestMovingInfo">
        <h2 class="mt-4">Moving information</h2>
        <hr />
        <div class="row">
          <div class="col-md-7">
            <div v-if="showLivedInBCSinceBirth">
              <RadioComponent
                :id="'lived-in-bc-' + index"
                v-model="livedInBCSinceBirth"
                label="Has your child lived in B.C. since birth?"
                :name="'lived-in-bc-' + index"
                :required="true"
                class-name="mt-3"
                :items="radioOptionsNoYes"
                @blur="handleBlurField(v$.livedInBCSinceBirth)"
              />
              <div
                v-if="v$.livedInBCSinceBirth.$dirty && v$.livedInBCSinceBirth.required.$invalid"
                class="text-danger"
                aria-live="assertive"
              >
                Please indicate whether your child has lived in B.C. since birth.
              </div>
            </div>
            <div v-if="showOriginTextField">
              <InputComponent
                v-model="moveFromOrigin"
                class-name="mt-3"
                label="Which province or jurisdiction did your child live in before moving to British Columbia?"
                maxlength="25"
                :required="true"
                :input-style="mediumStyles"
                @blur="handleBlurField(v$.moveFromOrigin)"
              />
              <div
                v-if="v$.moveFromOrigin.$dirty && v$.moveFromOrigin.required.$invalid"
                class="text-danger"
                aria-live="assertive"
              >
                Province or jurisdiction of origin is required.
              </div>
              <div
                v-if="
                  v$.moveFromOrigin.$dirty &&
                  v$.moveFromOrigin.cityStateProvinceContentValidator.$invalid
                "
                class="text-danger"
                aria-live="assertive"
              >
                Province or jurisdiction of origin must contain letters and may include numbers and
                special characters such as hyphens, periods, apostrophes and blank characters.
              </div>
            </div>
            <div v-if="showMovedPermanentlyQuestion">
              <RadioComponent
                :id="'permanent-move-' + index"
                v-model="madePermanentMove"
                label="Has your child moved to B.C. permanently?"
                :name="'permanent-move-' + index"
                :required="true"
                class-name="mt-3"
                :items="radioOptionsNoYes"
                @blur="handleBlurField(v$.madePermanentMove)"
              />
              <div
                v-if="v$.madePermanentMove.$dirty && v$.madePermanentMove.required.$invalid"
                class="text-danger"
                aria-live="assertive"
              >
                Please indicate whether your child has made a permanent move to B.C.
              </div>
              <div
                v-if="madePermanentMove === 'N' && status !== statusOptions.TemporaryResident"
                class="text-danger"
                aria-live="assertive"
              >
                You have indicated that a recent move to B.C. is not permanent. As a result, your
                child is not eligible for enrolment in MSP. For more information, contact Health
                Insurance BC at:
                <ContactInformation />
              </div>
            </div>
            <div v-if="madePermanentMove !== 'N' || status === statusOptions.TemporaryResident">
              <div v-if="showProvinceSelector">
                <RegionSelect
                  :id="'province-select-' + index"
                  v-model="moveFromOrigin"
                  class-name="mt-3"
                  :name="'province-select-' + index"
                  label="Which province is your child moving from?"
                  :required="true"
                  :disable-placeholder="true"
                  default-option-label="Please select a province"
                  :input-style="mediumStyles"
                  @blur="handleBlurField(v$.moveFromOrigin)"
                />
                <div
                  v-if="v$.moveFromOrigin.$dirty && v$.moveFromOrigin.required.$invalid"
                  class="text-danger"
                  aria-live="assertive"
                >
                  Province of origin is required.
                </div>
                <div
                  v-if="
                    v$.moveFromOrigin.$dirty &&
                    !v$.moveFromOrigin.required.$invalid &&
                    v$.moveFromOrigin.nonBCValidator.$invalid
                  "
                  class="text-danger"
                  aria-live="assertive"
                >
                  Province of origin cannot be B.C.
                </div>
              </div>
              <div v-if="showCountrySelector">
                <CountrySelect
                  :id="'country-select-' + index"
                  v-model="moveFromOrigin"
                  class-name="mt-3"
                  :name="'country-select-' + index"
                  label="Which jurisdiction is your child moving from?"
                  :required="true"
                  :disable-placeholder="true"
                  default-option-label="Please select a jurisdiction"
                  :input-style="mediumStyles"
                  @blur="handleBlurField(v$.moveFromOrigin)"
                />
                <div
                  v-if="v$.moveFromOrigin.$dirty && v$.moveFromOrigin.required.$invalid"
                  class="text-danger"
                  aria-live="assertive"
                >
                  Jursidiction of origin is required.
                </div>
                <div
                  v-if="
                    v$.moveFromOrigin.$dirty &&
                    !v$.moveFromOrigin.required.$invalid &&
                    v$.moveFromOrigin.nonCanadaValidator.$invalid
                  "
                  class="text-danger"
                  aria-live="assertive"
                >
                  Jursidiction of origin cannot be Canada.
                </div>
              </div>
              <div v-if="showMoveDateInputs">
                <DateInput
                  :id="'bc-move-' + index"
                  v-model="recentBCMoveDate"
                  :label="bcMoveDateLabel"
                  :name="'bc-move-' + index"
                  class-name="mt-3"
                  :required="true"
                  @blur="handleBlurField(v$.recentBCMoveDate)"
                  @process-date="handleProcessDateBCMove($event)"
                />
                <div v-if="bcMoveDateLabel === 'Most recent move to B.C.'">
                  <div
                    v-if="v$.recentBCMoveDate.$dirty && v$.recentBCMoveDate.required.$invalid"
                    class="text-danger"
                    aria-live="assertive"
                  >
                    Most recent move to B.C. is required.
                  </div>
                  <div
                    v-if="
                      v$.recentBCMoveDate.$dirty &&
                      !v$.recentBCMoveDate.required.$invalid &&
                      v$.recentBCMoveDate.dateDataValidator.$invalid
                    "
                    class="text-danger"
                    aria-live="assertive"
                  >
                    Invalid most recent move to B.C. date.
                  </div>
                  <div
                    v-if="
                      v$.recentBCMoveDate.$dirty &&
                      !v$.recentBCMoveDate.required.$invalid &&
                      !v$.recentBCMoveDate.dateDataValidator.$invalid &&
                      v$.recentBCMoveDate.pastDateValidator.$invalid
                    "
                    class="text-danger"
                    aria-live="assertive"
                  >
                    Most recent move to B.C. date cannot be in the future.
                  </div>
                  <div
                    v-if="
                      v$.recentBCMoveDate.$dirty &&
                      !v$.recentBCMoveDate.required.$invalid &&
                      !v$.recentBCMoveDate.dateDataValidator.$invalid &&
                      !v$.recentBCMoveDate.pastDateValidator.$invalid &&
                      v$.recentBCMoveDate.beforeBirthdateValidator.$invalid
                    "
                    class="text-danger"
                    aria-live="assertive"
                  >
                    Your child's most recent move to B.C. cannot be before your child's date of
                    birth.
                  </div>
                  <div
                    v-if="
                      v$.recentBCMoveDate.$dirty &&
                      !v$.recentBCMoveDate.required.$invalid &&
                      !v$.recentBCMoveDate.dateDataValidator.$invalid &&
                      !v$.recentBCMoveDate.pastDateValidator.$invalid &&
                      !v$.recentBCMoveDate.beforeBirthdateValidator.$invalid &&
                      v$.recentBCMoveDate.dateOrderValidator.$invalid
                    "
                    class="text-danger"
                    aria-live="assertive"
                  >
                    Your child's most recent move to B.C. cannot be before the arrival date in
                    Canada.
                  </div>
                </div>
                <div v-else>
                  <div
                    v-if="v$.recentBCMoveDate.$dirty && v$.recentBCMoveDate.required.$invalid"
                    class="text-danger"
                    aria-live="assertive"
                  >
                    Arrival date in B.C. is required.
                  </div>
                  <div
                    v-if="
                      v$.recentBCMoveDate.$dirty &&
                      !v$.recentBCMoveDate.required.$invalid &&
                      v$.recentBCMoveDate.dateDataValidator.$invalid
                    "
                    class="text-danger"
                    aria-live="assertive"
                  >
                    Invalid arrival date in B.C.
                  </div>
                  <div
                    v-if="
                      v$.recentBCMoveDate.$dirty &&
                      !v$.recentBCMoveDate.required.$invalid &&
                      !v$.recentBCMoveDate.dateDataValidator.$invalid &&
                      v$.recentBCMoveDate.pastDateValidator.$invalid
                    "
                    class="text-danger"
                    aria-live="assertive"
                  >
                    Arrival date in B.C. cannot be in the future.
                  </div>
                  <div
                    v-if="
                      v$.recentBCMoveDate.$dirty &&
                      !v$.recentBCMoveDate.required.$invalid &&
                      !v$.recentBCMoveDate.dateDataValidator.$invalid &&
                      !v$.recentBCMoveDate.pastDateValidator.$invalid &&
                      v$.recentBCMoveDate.beforeBirthdateValidator.$invalid
                    "
                    class="text-danger"
                    aria-live="assertive"
                  >
                    Your child's arrival date in B.C. cannot be before your child's date of birth.
                  </div>
                  <div
                    v-if="
                      v$.recentBCMoveDate.$dirty &&
                      !v$.recentBCMoveDate.required.$invalid &&
                      !v$.recentBCMoveDate.dateDataValidator.$invalid &&
                      !v$.recentBCMoveDate.pastDateValidator.$invalid &&
                      !v$.recentBCMoveDate.beforeBirthdateValidator.$invalid &&
                      v$.recentBCMoveDate.dateOrderValidator.$invalid
                    "
                    class="text-danger"
                    aria-live="assertive"
                  >
                    Your child's arrival date in B.C. cannot be before the arrival date in Canada.
                  </div>
                </div>
                <DateInput
                  :id="'canada-arrival-date-' + index"
                  v-model="canadaArrivalDate"
                  :label="canadaArrivalDateLabel"
                  :name="'canada-arrival-date-' + index"
                  class-name="mt-3"
                  :required="canadaArrivalDateLabel === 'Arrival date in Canada'"
                  @blur="handleBlurField(v$.canadaArrivalDate)"
                  @process-date="handleProcessDateCanadaArrival($event)"
                />
                <div
                  v-if="v$.canadaArrivalDate.$dirty && v$.canadaArrivalDate.required.$invalid"
                  class="text-danger"
                  aria-live="assertive"
                >
                  Arrival date in Canada is required.
                </div>
                <div
                  v-if="
                    v$.canadaArrivalDate.$dirty && v$.canadaArrivalDate.dateDataValidator.$invalid
                  "
                  class="text-danger"
                  aria-live="assertive"
                >
                  Invalid arrival date in Canada.
                </div>
                <div
                  v-if="
                    v$.canadaArrivalDate.$dirty &&
                    !v$.canadaArrivalDate.dateDataValidator.$invalid &&
                    v$.canadaArrivalDate.pastDateValidator.$invalid
                  "
                  class="text-danger"
                  aria-live="assertive"
                >
                  Arrival date in Canada cannot be in the future.
                </div>
                <div
                  v-if="
                    v$.canadaArrivalDate.$dirty &&
                    !v$.canadaArrivalDate.dateDataValidator.$invalid &&
                    !v$.canadaArrivalDate.pastDateValidator.$invalid &&
                    v$.canadaArrivalDate.beforeBirthdateValidator.$invalid
                  "
                  class="text-danger"
                  aria-live="assertive"
                >
                  Your child's arrival date in Canada cannot be before your child's date of birth.
                </div>
                <div
                  v-if="
                    v$.canadaArrivalDate.$dirty &&
                    !v$.canadaArrivalDate.dateDataValidator.$invalid &&
                    !v$.canadaArrivalDate.pastDateValidator.$invalid &&
                    !v$.canadaArrivalDate.beforeBirthdateValidator.$invalid &&
                    v$.canadaArrivalDate.dateOrderValidator.$invalid
                  "
                  class="text-danger"
                  aria-live="assertive"
                >
                  Your child's arrival date in Canada cannot be after the move to B.C. date.
                </div>
              </div>
              <div v-if="showPreviousHealthNumber">
                <InputComponent
                  :id="'health-number-' + index"
                  v-model="previousHealthNumber"
                  class-name="mt-3"
                  :name="'health-number-' + index"
                  label="Health Number from that province (optional)"
                  maxlength="50"
                  :input-style="mediumStyles"
                />
              </div>
              <RadioComponent
                :id="'outside-bc-' + index"
                v-model="outsideBCLast12Months"
                label="Since your child arrived in B.C., have they left the province for more than 30 days in total in the past 12 months?"
                :name="'outside-bc-' + index"
                :required="true"
                class-name="mt-3"
                :items="radioOptionsNoYes"
                @blur="handleBlurField(v$.outsideBCLast12Months)"
              >
                <template #description>
                  <span class="field-description">
                    If your child has been living in B.C. for less than 12 months, please indicate
                    any absences since arrival.
                  </span>
                </template>
              </RadioComponent>
              <div
                v-if="v$.outsideBCLast12Months.$dirty && v$.outsideBCLast12Months.required.$invalid"
                class="text-danger"
                aria-live="assertive"
              >
                Please indicate whether your child has been outside B.C. in the past 12 months.
              </div>
              <div
                v-if="outsideBCLast12Months === 'Y'"
                class="tabbed-section"
              >
                <InputComponent
                  :id="'outside-bc-reason-' + index"
                  v-model="outsideBCLast12MonthsReason"
                  class-name="mt-3"
                  :name="'outside-bc-reason-' + index"
                  label="Reason for departure"
                  maxlength="20"
                  :required="true"
                  :input-style="mediumStyles"
                  @blur="handleBlurField(v$.outsideBCLast12MonthsReason)"
                />
                <div
                  v-if="
                    v$.outsideBCLast12MonthsReason.$dirty &&
                    v$.outsideBCLast12MonthsReason.required.$invalid
                  "
                  class="text-danger"
                  aria-live="assertive"
                >
                  Reason for departure is required.
                </div>
                <div
                  v-if="
                    v$.outsideBCLast12MonthsReason.$dirty &&
                    v$.outsideBCLast12MonthsReason.reasonDestinationContentValidator.$invalid
                  "
                  class="text-danger"
                  aria-live="assertive"
                >
                  Reason must contain letters and may include numbers and special characters such as
                  a hyphen, period, apostrophe, number sign, ampersand, forward slash, and blank
                  characters.
                </div>
                <InputComponent
                  :id="'outside-bc-destination-' + index"
                  v-model="outsideBCLast12MonthsDestination"
                  class-name="mt-3"
                  :name="'outside-bc-destination-' + index"
                  label="Location"
                  maxlength="20"
                  :required="true"
                  :input-style="mediumStyles"
                  @blur="handleBlurField(v$.outsideBCLast12MonthsDestination)"
                />
                <div
                  v-if="
                    v$.outsideBCLast12MonthsDestination.$dirty &&
                    v$.outsideBCLast12MonthsDestination.required.$invalid
                  "
                  class="text-danger"
                  aria-live="assertive"
                >
                  Location is required.
                </div>
                <div
                  v-if="
                    v$.outsideBCLast12MonthsDestination.$dirty &&
                    v$.outsideBCLast12MonthsDestination.reasonDestinationContentValidator.$invalid
                  "
                  class="text-danger"
                  aria-live="assertive"
                >
                  Location must contain letters and may include numbers and special characters such
                  as a hyphen, period, apostrophe, number sign, ampersand, forward slash, and blank
                  characters.
                </div>
                <DateInput
                  :id="'outside-bc-departure-' + index"
                  v-model="outsideBCLast12MonthsDepartureDate"
                  label="Departure date"
                  :name="'outside-bc-departure-' + index"
                  class-name="mt-3"
                  :required="true"
                  @blur="handleBlurField(v$.outsideBCLast12MonthsDepartureDate)"
                  @process-date="handleProcessDate12MonthsDeparture($event)"
                />
                <div
                  v-if="
                    v$.outsideBCLast12MonthsDepartureDate.$dirty &&
                    v$.outsideBCLast12MonthsDepartureDate.required.$invalid
                  "
                  class="text-danger"
                  aria-live="assertive"
                >
                  Departure date is required.
                </div>
                <div
                  v-if="
                    v$.outsideBCLast12MonthsDepartureDate.$dirty &&
                    v$.outsideBCLast12MonthsDepartureDate.dateDataValidator.$invalid
                  "
                  class="text-danger"
                  aria-live="assertive"
                >
                  Invalid departure date.
                </div>
                <div
                  v-if="
                    v$.outsideBCLast12MonthsDepartureDate.$dirty &&
                    v$.outsideBCLast12MonthsDepartureDate.departureDateValidator.$invalid
                  "
                  class="text-danger"
                  aria-live="assertive"
                >
                  Departure date must be within the last 12 months and prior to return date.
                </div>
                <DateInput
                  :id="'outside-bc-return-' + index"
                  v-model="outsideBCLast12MonthsReturnDate"
                  label="Return date"
                  :name="'outside-bc-return-' + index"
                  class-name="mt-3"
                  :required="true"
                  @blur="handleBlurField(v$.outsideBCLast12MonthsReturnDate)"
                  @process-date="handleProcessDate12MonthsReturn($event)"
                />
                <div
                  v-if="
                    v$.outsideBCLast12MonthsReturnDate.$dirty &&
                    v$.outsideBCLast12MonthsReturnDate.required.$invalid
                  "
                  class="text-danger"
                  aria-live="assertive"
                >
                  Return date is required.
                </div>
                <div
                  v-if="
                    v$.outsideBCLast12MonthsReturnDate.$dirty &&
                    v$.outsideBCLast12MonthsReturnDate.dateDataValidator.$invalid
                  "
                  class="text-danger"
                  aria-live="assertive"
                >
                  Invalid return date.
                </div>
                <div
                  v-if="
                    v$.outsideBCLast12MonthsReturnDate.$dirty &&
                    v$.outsideBCLast12MonthsReturnDate.returnDateValidator.$invalid
                  "
                  class="text-danger"
                  aria-live="assertive"
                >
                  Return date must be within the last 12 months and after departure date.
                </div>
              </div>
              <RadioComponent
                :id="'has-bc-health-number-' + index"
                v-model="hasPreviousBCHealthNumber"
                label="Does your child have a previous B.C. Personal Health Number?"
                :name="'has-bc-health-number-' + index"
                :required="true"
                class-name="mt-3"
                :items="radioOptionsNoYes"
                @blur="handleBlurField(v$.hasPreviousBCHealthNumber)"
              />
              <div
                v-if="
                  v$.hasPreviousBCHealthNumber.$dirty &&
                  v$.hasPreviousBCHealthNumber.required.$invalid
                "
                class="text-danger"
                aria-live="assertive"
              >
                Please indicate whether your child has a previous B.C. Personal Health Number.
              </div>
              <div
                v-if="hasPreviousBCHealthNumber === 'Y'"
                class="tabbed-section"
              >
                <PhnInput
                  :id="'bc-phn-' + index"
                  v-model="previousBCHealthNumber"
                  class-name="mt-3"
                  :name="'bc-phn-' + index"
                  label="Your child's previous B.C. Personal Health Number (optional)"
                  placeholder="1111 111 111"
                  :input-style="mediumStyles"
                  @blur="handleBlurField(v$.previousBCHealthNumber)"
                />
                <span class="field-description"> This number appears on the BC Services Card </span>
                <div
                  v-if="
                    v$.previousBCHealthNumber.$dirty &&
                    (v$.previousBCHealthNumber.phnValidator.$invalid ||
                      v$.previousBCHealthNumber.phnFirstDigitValidator.$invalid)
                  "
                  class="text-danger"
                  aria-live="assertive"
                >
                  Personal Health Number is not valid.
                </div>
              </div>
              <div v-if="showDischargeInputs">
                <RadioComponent
                  :id="'been-released-' + index"
                  v-model="hasBeenReleasedFromInstitution"
                  label="Has your child been released from the Canadian Armed Forces or an institution?"
                  :name="'been-released-' + index"
                  :required="true"
                  class-name="mt-3"
                  :items="radioOptionsNoYes"
                  @blur="handleBlurField(v$.hasBeenReleasedFromInstitution)"
                />
                <div
                  v-if="
                    v$.hasBeenReleasedFromInstitution.$dirty &&
                    v$.hasBeenReleasedFromInstitution.required.$invalid
                  "
                  class="text-danger"
                  aria-live="assertive"
                >
                  Please indicate whether your child has been released from an institution.
                </div>
              </div>
              <div
                v-if="showDischargeInputs && hasBeenReleasedFromInstitution === 'Y'"
                class="tabbed-section"
              >
                <DateInput
                  :id="'discharge-date-' + index"
                  v-model="dischargeDate"
                  label="Discharge date"
                  :name="'discharge-date-' + index"
                  class-name="mt-3"
                  :required="true"
                  @blur="handleBlurField(v$.dischargeDate)"
                  @process-date="handleProcessDateDischarge($event)"
                />
                <div
                  v-if="v$.dischargeDate.$dirty && v$.dischargeDate.required.$invalid"
                  class="text-danger"
                  aria-live="assertive"
                >
                  Discharge date is required.
                </div>
                <div
                  v-if="v$.dischargeDate.$dirty && v$.dischargeDate.dateDataValidator.$invalid"
                  class="text-danger"
                  aria-live="assertive"
                >
                  Invalid discharge date.
                </div>
                <div
                  v-if="v$.dischargeDate.$dirty && v$.dischargeDate.dischargeDateValidator.$invalid"
                  class="text-danger"
                  aria-live="assertive"
                >
                  Discharge date cannot be before your child's date of birth.
                </div>
                <div
                  v-if="v$.dischargeDate.$dirty && v$.dischargeDate.pastDateValidator.$invalid"
                  class="text-danger"
                  aria-live="assertive"
                >
                  Discharge date cannot be in the future.
                </div>
              </div>
            </div>
          </div>
          <div class="col-md-5 mt-3">
            <TipBox>
              <p>
                A permanent move means that you intend to make B.C. your primary residence for 6
                months or longer. If you leave B.C. within 6 months of enrolling for MSP, you may
                have to repay your medical expenses.
              </p>
            </TipBox>
          </div>
        </div>
        <div v-if="requestSchoolInfo">
          <h2 class="mt-3">School Information</h2>
          <p class="m-0">
            Enter information for the school that your child is attending. (They must be in
            full-time attendance.)
          </p>
          <hr />
          <div class="row">
            <div class="col">
              <InputComponent
                :id="'school-name-' + index"
                v-model="schoolName"
                label="School name"
                class-name="mt-3"
                maxlength="50"
                :input-style="mediumStyles"
                @blur="handleBlurField(v$.schoolName)"
              />
              <div
                v-if="v$.schoolName.$dirty && v$.schoolName.required.$invalid"
                class="text-danger"
                aria-live="assertive"
              >
                School name is required.
              </div>
              <div
                v-if="v$.schoolName.$dirty && v$.schoolName.schoolNameContentValidator.$invalid"
                class="text-danger"
                aria-live="assertive"
              >
                School name must contain letters and may include numbers and special characters such
                as a hyphen, period, apostrophe, number sign, ampersand, forward slash, and blank
                characters.
              </div>
              <AddressDoctorInput
                v-if="isAddressValidatorEnabled && schoolCountry === 'Canada'"
                :id="`school-address-line1-${index}`"
                v-model="schoolAddressLine1"
                label="Full street address, rural route, PO box or general delivery"
                class="mt-3"
                maxlength="25"
                service-url="/ahdc/api/address"
                :input-style="mediumStyles"
                @address-selected="handleSchoolAddressSelected($event)"
                @blur="handleBlurField(v$.schoolAddressLine1)"
              />
              <InputComponent
                v-else
                :id="'school-address-line1-' + index"
                v-model="schoolAddressLine1"
                label="Full street address, rural route, PO box or general delivery"
                class-name="mt-3"
                maxlength="25"
                :input-style="mediumStyles"
                @blur="handleBlurField(v$.schoolAddressLine1)"
              />
              <div
                v-if="v$.schoolAddressLine1.$dirty && v$.schoolAddressLine1.required.$invalid"
                class="text-danger"
                aria-live="assertive"
              >
                Street address is required.
              </div>
              <div
                v-if="
                  v$.schoolAddressLine1.$dirty &&
                  v$.schoolAddressLine1.addressLineContentValidator.$invalid
                "
                class="text-danger"
                aria-live="assertive"
              >
                Full street address, rural route, PO box or general delivery must contain letters or
                numbers, and may include special characters such as a hyphen, period, apostrophe,
                number sign, ampersand, forward slash, and blank characters.
              </div>
              <InputComponent
                :id="'school-address-line2-' + index"
                v-model="schoolAddressLine2"
                label="Address Line 2 (optional)"
                class-name="mt-3"
                maxlength="25"
                :input-style="mediumStyles"
                @blur="handleBlurField(v$.schoolAddressLine2)"
              />
              <div
                v-if="
                  v$.schoolAddressLine2.$dirty &&
                  v$.schoolAddressLine2.addressLineContentValidator.$invalid
                "
                class="text-danger"
                aria-live="assertive"
              >
                Full street address, rural route, PO box or general delivery must contain letters or
                numbers, and may include special characters such as a hyphen, period, apostrophe,
                number sign, ampersand, forward slash, and blank characters.
              </div>
              <InputComponent
                :id="'school-address-line3-' + index"
                v-model="schoolAddressLine3"
                label="Address Line 3 (optional)"
                class-name="mt-3"
                maxlength="25"
                :input-style="mediumStyles"
                @blur="handleBlurField(v$.schoolAddressLine3)"
              />
              <div
                v-if="
                  v$.schoolAddressLine3.$dirty &&
                  v$.schoolAddressLine3.addressLineContentValidator.$invalid
                "
                class="text-danger"
                aria-live="assertive"
              >
                Full street address, rural route, PO box or general delivery must contain letters or
                numbers, and may include special characters such as a hyphen, period, apostrophe,
                number sign, ampersand, forward slash, and blank characters.
              </div>
              <InputComponent
                :id="'school-city-' + index"
                v-model="schoolCity"
                label="City"
                class-name="mt-3"
                maxlength="25"
                :input-style="mediumStyles"
                @blur="handleBlurField(v$.schoolCity)"
              />
              <div
                v-if="v$.schoolCity.$dirty && v$.schoolCity.required.$invalid"
                class="text-danger"
                aria-live="assertive"
              >
                City is required.
              </div>
              <div
                v-if="
                  v$.schoolCity.$dirty && v$.schoolCity.cityStateProvinceContentValidator.$invalid
                "
                class="text-danger"
                aria-live="assertive"
              >
                City must contain letters and may include numbers and special characters such as
                hyphens, periods, apostrophes and blank characters.
              </div>
              <div v-if="schoolCountry !== 'Canada'">
                <InputComponent
                  :id="'school-province-' + index"
                  v-model="schoolProvinceOrState"
                  label="Province or state"
                  class-name="mt-3"
                  maxlength="25"
                  :input-style="mediumStyles"
                  @blur="handleBlurField(v$.schoolProvinceOrState)"
                />
                <div
                  v-if="
                    v$.schoolProvinceOrState.$dirty && v$.schoolProvinceOrState.required.$invalid
                  "
                  class="text-danger"
                  aria-live="assertive"
                >
                  Province/state is required.
                </div>
                <div
                  v-if="
                    v$.schoolProvinceOrState.$dirty &&
                    v$.schoolProvinceOrState.cityStateProvinceContentValidator.$invalid
                  "
                  class="text-danger"
                  aria-live="assertive"
                >
                  Province/state must contain letters and may include numbers and special characters
                  such as hyphens, periods, apostrophes and blank characters.
                </div>
              </div>
              <div v-else>
                <RegionSelect
                  :id="'school-province-select-' + index"
                  v-model="schoolProvinceOrState"
                  class-name="mt-3"
                  :name="'school-province-select-' + index"
                  label="Province"
                  :disable-placeholder="true"
                  default-option-label="Please select a province"
                  :input-style="mediumStyles"
                  @blur="handleBlurField(v$.schoolProvinceOrState)"
                />
                <div
                  v-if="
                    v$.schoolProvinceOrState.$dirty && v$.schoolProvinceOrState.required.$invalid
                  "
                  class="text-danger"
                  aria-live="assertive"
                >
                  Province is required.
                </div>
              </div>
              <CountrySelect
                :id="'school-country-select-' + index"
                v-model="schoolCountry"
                class-name="mt-3"
                :name="'school-country-select-' + index"
                label="Jurisdiction"
                :disable-placeholder="true"
                default-option-label="Please select a jurisdiction"
                :input-style="mediumStyles"
                @blur="handleBlurField(v$.schoolCountry)"
              />
              <div
                v-if="v$.schoolCountry.$dirty && v$.schoolCountry.required.$invalid"
                class="text-danger"
                aria-live="assertive"
              >
                Jurisdiction is required.
              </div>
              <div v-if="schoolCountry === 'Canada'">
                <PostalCodeInput
                  :id="'school-postal-code-' + index"
                  v-model="schoolPostalCode"
                  label="Postal Code"
                  class-name="mt-3"
                  :input-style="smallStyles"
                  @blur="handleBlurField(v$.schoolPostalCode)"
                />
                <div
                  v-if="v$.schoolPostalCode.$dirty && v$.schoolPostalCode.required.$invalid"
                  class="text-danger"
                  aria-live="assertive"
                >
                  Postal Code is required.
                </div>
                <div
                  v-if="
                    v$.schoolPostalCode.$dirty &&
                    !v$.schoolPostalCode.required.$invalid &&
                    v$.schoolPostalCode.completePostalCodeValidator.$invalid
                  "
                  class="text-danger"
                  aria-live="assertive"
                >
                  Must be in the format A1A 1A1.
                </div>
              </div>
              <div v-else>
                <InputComponent
                  :id="'school-zip-code-' + index"
                  v-model="schoolPostalCode"
                  label="Postal Code or Zip Code"
                  class-name="mt-3"
                  maxlength="20"
                  :input-style="mediumStyles"
                  @blur="handleBlurField(v$.schoolPostalCode)"
                />
                <div
                  v-if="v$.schoolPostalCode.$dirty && v$.schoolPostalCode.required.$invalid"
                  class="text-danger"
                  aria-live="assertive"
                >
                  Postal/Zip Code is required.
                </div>
                <div
                  v-if="
                    v$.schoolPostalCode.$dirty &&
                    v$.schoolPostalCode.specialCharacterValidator.$invalid
                  "
                  class="text-danger"
                  aria-live="assertive"
                >
                  Postal/Zip Code cannot include special characters except hyphen, period,
                  apostrophe, number sign and blank space.
                </div>
              </div>
              <DateInput
                :id="'school-departure-date-' + index"
                v-model="schoolDepartureDate"
                label="Original departure date from B.C. (if school is outside B.C.)"
                class="mt-3"
                @blur="handleBlurField(v$.schoolDepartureDate)"
                @process-date="handleProcessDateSchoolDeparture($event)"
              />
              <div
                v-if="
                  schoolProvinceOrState !== 'British Columbia' &&
                  v$.schoolDepartureDate.$dirty &&
                  v$.schoolDepartureDate.required.$invalid
                "
                class="text-danger"
                aria-live="assertive"
              >
                School departure date is required.
              </div>
              <div
                v-if="
                  v$.schoolDepartureDate.$dirty && v$.schoolDepartureDate.dateDataValidator.$invalid
                "
                class="text-danger"
                aria-live="assertive"
              >
                Invalid school departure date.
              </div>
              <div
                v-if="
                  v$.schoolDepartureDate.$dirty && v$.schoolDepartureDate.pastDateValidator.$invalid
                "
                class="text-danger"
                aria-live="assertive"
              >
                School departure date cannot be in the future.
              </div>
              <DateInput
                :id="'school-completion-date-' + index"
                v-model="schoolCompletionDate"
                label="Expected school completion date"
                class="mt-3"
                @blur="handleBlurField(v$.schoolCompletionDate)"
                @process-date="handleProcessDateSchoolCompletion($event)"
              />
              <div
                v-if="v$.schoolCompletionDate.$dirty && v$.schoolCompletionDate.required.$invalid"
                class="text-danger"
                aria-live="assertive"
              >
                Expected school completion date is required.
              </div>
              <div
                v-if="
                  v$.schoolCompletionDate.$dirty &&
                  v$.schoolCompletionDate.dateDataValidator.$invalid
                "
                class="text-danger"
                aria-live="assertive"
              >
                Invalid estimated school completion date.
              </div>
              <div
                v-if="
                  v$.schoolCompletionDate.$dirty &&
                  v$.schoolCompletionDate.futureDateValidator.$invalid
                "
                class="text-danger"
                aria-live="assertive"
              >
                Estimated school completion date cannot be in the past.
              </div>
              <RadioComponent
                :id="'will-reside-in-bc-after-studies-' + index"
                v-model="willResideInBCAfterStudies"
                label="Will your child reside in B.C. after completing their studies?"
                class="mt-3"
                :name="'will-reside-in-bc-after-studies-' + index"
                :items="radioOptionsNoYes"
                @blur="handleBlurField(v$.willResideInBCAfterStudies)"
              />
              <div
                v-if="
                  v$.willResideInBCAfterStudies.$dirty &&
                  v$.willResideInBCAfterStudies.required.$invalid
                "
                class="text-danger"
                aria-live="assertive"
              >
                This field is required.
              </div>
              <div
                v-if="
                  v$.willResideInBCAfterStudies.$dirty &&
                  v$.willResideInBCAfterStudies.permanentMoveValidator.$invalid
                "
                class="text-danger"
                aria-live="assertive"
              >
                To qualify for provincial health care benefits a person must be a resident of B.C.
                As your child intends to leave B.C. when their studies are completed, they are not
                eligible for MSP coverage. Please contact the health care plan in your home province
                for information about medical coverage while studying in B.C.
              </div>
            </div>
            <div class="col-md-4 mt-3 ms-auto">
              <TipBox>
                <p><b>Tip</b></p>
                <p>
                  When entering your address: If your address includes a unit number, place the unit
                  number before the building number with a hyphen in between (For example: "105-927
                  Avenue"). This should allow for accurate recognition of your address. If your
                  address is not found, enter it manually.
                </p>
              </TipBox>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import useVuelidate from "@vuelidate/core";
import {
  dateDataRequiredValidator,
  canadaArrivalDateRequiredChildValidator,
  dateDataValidator,
  nameValidator,
  nonBCValidator,
  nonCanadaValidator,
  reasonDestinationContentValidator,
  pastDateValidator,
  phnFirstDigitValidator,
} from "@/helpers/validators";
import {
  AddressDoctorInput,
  CountrySelect,
  RegionSelect,
  SelectComponent,
  RadioComponent,
  InputComponent,
  DateInput,
  PhnInput,
  PostalCodeInput,
  FileUploader,
  optionalValidator,
  futureDateValidator,
  distantPastValidator,
  getProvinceNameByCode,
  phnValidator,
  replaceSpecialCharacters,
  specialCharacterValidator,
  truncateAddressLines,
} from "common-lib-vue";
import { required } from "@vuelidate/validators";
import { addYears, isSameDay, startOfToday, subDays, subYears, addDays } from "date-fns";
import pageContentMixin from "@/mixins/page-content-mixin";
import {
  selectOptionsImmigrationStatus,
  selectOptionsCitizenshipSupportDocuments,
  selectOptionsPermanentResidentSupportDocuments,
  selectOptionWorkPermitSupportDocument,
  selectOptionStudyPermitSupportDocument,
  selectOptionReligiousWorkSupportDocument,
  selectOptionDiplomaticFoilSupportDocument,
  selectOptionVisitorVisaSupportDocument,
  selectOptionsChildNameChangeSupportDocuments,
} from "@/constants/select-options";
import {
  radioOptionsNoYes,
  radioOptionsChildAge,
  radioOptionsCitizenStatusReasons,
  radioOptionsTemporaryResidentStatusReasons,
  radioOptionsOverageChildTemporaryResidentStatusReasons,
  radioOptionsGender,
} from "@/constants/radio-options";
import { StatusInCanada, CanadianStatusReasons } from "@/constants/immigration-status-types";
import { SupportDocumentTypes } from "@/constants/document-types";
import { ChildAgeTypes } from "../../constants/child-age-types";
import { isAfter, isBefore } from "date-fns";
import TipBox from "@/components/TipBox.vue";
import SampleImageTipBox from "@/components/SampleImageTipBox.vue";
import SampleDocTipBox from "@/components/SampleDocTipBox.vue";
import { mediumStyles, smallStyles } from "@/constants/input-styles";
import spaEnvService from "@/services/spa-env-service";
import {
  firstNameMaxLength,
  middleNameMaxLength,
  lastNameMaxLength,
} from "@/constants/html-validations.js";
import ContactInformation from "@/components/ContactInformation.vue";

export const birthDatePastValidator = (value) => {
  return pastDateValidator(value) || isSameDay(value, startOfToday());
};

export const birthDateYouthValidator = (value, vm) => {
  if (vm.ageRange === ChildAgeTypes.Child0To18) {
    return isAfter(value, addYears(startOfToday(), -19));
  }

  return true;
};

export const birthDateStudentValidator = (value, vm) => {
  if (vm.ageRange === ChildAgeTypes.Child18To24) {
    return (
      isAfter(value, addYears(startOfToday(), -25)) &&
      isBefore(value, addDays(addYears(startOfToday(), -18), 1))
    );
  }

  return true;
};

export const beforeBirthdateValidator = (value, vm) => {
  if (value && vm.birthDate && vm.birthDate.getTime() > value.getTime()) {
    return false;
  }

  return true;
};

export const dateOrderValidator = (value, vm) => {
  if (!value) {
    return false;
  }

  if (vm.birthDate) {
    if (vm.birthDate.getTime() > value.getTime()) {
      return false;
    }

    if (!vm.canadaArrivalDate || !vm.recentBCMoveDate) {
      return true;
    }
  }

  if (vm.recentBCMoveDate && vm.canadaArrivalDate) {
    return vm.recentBCMoveDate.getTime() >= vm.canadaArrivalDate.getTime();
  }

  return true;
};

export const departureDateValidator = (value, vm) => {
  const past12Months = subYears(subDays(startOfToday(), 1), 1);
  const returnDate = vm.outsideBCLast12MonthsReturnDate;
  return (
    isAfter(value, past12Months) && // Is within the last 12 months
    (!returnDate || isBefore(value, addDays(returnDate, 1))) && // Is before or equal to return date
    isBefore(value, startOfToday())
  ); // Is before or equal to date today
};

export const returnDateValidator = (value, vm) => {
  const past12Months = subYears(subDays(startOfToday(), 1), 1);
  const departureDate = vm.outsideBCLast12MonthsDepartureDate;
  return (
    isAfter(value, past12Months) && // Is within the last 12 months
    (!departureDate || isAfter(value, subDays(departureDate, 1))) && // Is after or equal to departure date
    isBefore(value, startOfToday())
  ); // Is before or equal to date today
};

export const dischargeDateValidator = (value, vm) => {
  if (vm.birthDate && vm.birthDate.getTime() > value.getTime()) {
    return false;
  }

  return true;
};

export const permanentMoveValidator = (value, vm) => {
  return value === "Y" || (vm && vm.status === StatusInCanada.TemporaryResident);
};

export const completePostalCodeValidator = (value) => {
  if (value === "" || value === null) {
    // Don't show error if field is blank.
    return true;
  }
  return value.length === 7;
};

export const schoolNameContentValidator = (value) => {
  if (value === "" || value === null || value === undefined) {
    // Don't show content error if field is blank.
    return true;
  }
  const criteriaAllowedCharecters = /^[0-9a-zA-Z-.'#& /]*$/;
  const criteriaMustHaveLetter = /.*[a-z].*/i;
  return criteriaAllowedCharecters.test(value) && criteriaMustHaveLetter.test(value);
};

export const addressLineContentValidator = (value) => {
  if (value === "" || value === null || value === undefined) {
    // Don't show content error if field is blank.
    return true;
  }
  const criteriaAllowedCharecters = /^[0-9a-zA-Z-.'#& /]*$/;
  const criteriaMustHaveLetterOrNumber = /.*[a-z0-9].*/i;
  return criteriaAllowedCharecters.test(value) && criteriaMustHaveLetterOrNumber.test(value);
};

export const cityStateProvinceContentValidator = (value) => {
  if (value === "" || value === null || value === undefined) {
    // Don't show content error if field is blank.
    return true;
  }
  const criteriaAllowedCharecters = /^[0-9a-zA-Z-.' ]*$/;
  const criteriaMustHaveLetter = /.*[a-z].*/i;
  return criteriaAllowedCharecters.test(value) && criteriaMustHaveLetter.test(value);
};

export const uniquePHNValidator = (value, vm) => {
  const phns = vm.usedPHNs.filter((phn) => phn === value);
  return !!value && phns.length <= 1;
};

export default {
  name: "ChildItem",
  components: {
    AddressDoctorInput,
    CountrySelect,
    RegionSelect,
    SelectComponent,
    RadioComponent,
    InputComponent,
    DateInput,
    PhnInput,
    FileUploader,
    TipBox,
    SampleImageTipBox,
    PostalCodeInput,
    ContactInformation,
    SampleDocTipBox,
  },
  mixins: [pageContentMixin],
  props: {
    childData: { type: Object, default: null },
    index: { type: Number, default: null },
    usedPHNs: {
      type: Array,
      default: () => {
        return [];
      },
    },
  },
  emits: ["updateChild"],
  setup() {
    return { v$: useVuelidate() };
  },
  data: () => {
    return {
      pageLoaded: false,
      firstNameMaxLength,
      middleNameMaxLength,
      lastNameMaxLength,
      // Radio and select options
      radioChildAgeOptions: radioOptionsChildAge,
      radioGenderOptions: radioOptionsGender,
      radioOptionsNoYes: radioOptionsNoYes,
      statusOptions: StatusInCanada,
      canadianStatusReasons: CanadianStatusReasons,
      childAgeTypes: ChildAgeTypes,
      citizenshipStatusOptions: selectOptionsImmigrationStatus,
      citizenshipStatusReasonOptions: radioOptionsCitizenStatusReasons,
      nameChangeSupportDocumentOptions: selectOptionsChildNameChangeSupportDocuments,
      temporaryResidentStatusReasonOptions: radioOptionsTemporaryResidentStatusReasons,
      overageChildTemporaryResidentStatusReasonOptions:
        radioOptionsOverageChildTemporaryResidentStatusReasons,
      supportDocumentTypes: SupportDocumentTypes,
      mediumStyles: mediumStyles,
      smallStyles: smallStyles,
      // Data to be saved
      collapsed: false,

      ageRange: null,
      firstName: null,
      middleName: null,
      lastName: null,
      birthDate: null,
      birthDateData: null,
      personalHealthNumber: null,
      gender: null,

      status: null,
      statusReason: null,
      citizenshipSupportDocumentType: null,
      genderMatches: null,
      citizenshipSupportDocuments: [],
      isNameChanged: null,
      nameChangeSupportDocumentType: null,
      nameChangeSupportDocuments: [],

      moveFromOrigin: null,
      livedInBCSinceBirth: null,
      previousHealthNumber: null,
      recentBCMoveDate: null,
      recentBCMoveDateData: null,
      canadaArrivalDate: null,
      canadaArrivalDateData: null,
      madePermanentMove: null,
      outsideBCLast12Months: null,
      outsideBCLast12MonthsReason: null,
      outsideBCLast12MonthsDestination: null,
      outsideBCLast12MonthsDepartureDate: null,
      outsideBCLast12MonthsDepartureDateData: null,
      outsideBCLast12MonthsReturnDate: null,
      outsideBCLast12MonthsReturnDateData: null,
      hasPreviousBCHealthNumber: null,
      previousBCHealthNumber: null,
      hasBeenReleasedFromInstitution: null,
      dischargeDate: null,
      dischargeDateData: null,

      schoolName: null,
      schoolAddressLine1: null,
      schoolAddressLine2: null,
      schoolAddressLine3: null,
      schoolCity: null,
      schoolProvinceOrState: null,
      schoolCountry: null,
      schoolPostalCode: null,
      schoolDepartureDate: null,
      schoolDepartureDateData: null,
      schoolCompletionDate: null,
      schoolCompletionDateData: null,
      willResideInBCAfterStudies: null,
    };
  },
  computed: {
    requestAgeRange() {
      return this.$store.state.enrolmentModule.isApplyingForMSP;
    },
    requestGender() {
      return this.$store.state.enrolmentModule.isApplyingForMSP;
    },
    requestPersonalHealthNumber() {
      return !this.$store.state.enrolmentModule.isApplyingForMSP;
    },
    requestImmigrationStatus() {
      return this.$store.state.enrolmentModule.isApplyingForMSP;
    },
    requestMovingInfo() {
      return (
        this.$store.state.enrolmentModule.isApplyingForMSP &&
        this.citizenshipSupportDocuments.length > 0 &&
        (this.isNameChanged === "N" || this.nameChangeSupportDocuments.length > 0)
      );
    },
    requestSchoolInfo() {
      return (
        this.$store.state.enrolmentModule.isApplyingForMSP &&
        this.ageRange === this.childAgeTypes.Child18To24
      );
    },
    citizenshipSupportDocumentOptions() {
      let options;

      if (this.status === StatusInCanada.PermanentResident) {
        options = selectOptionsPermanentResidentSupportDocuments;
      } else if (this.status === StatusInCanada.TemporaryResident) {
        if (this.statusReason === CanadianStatusReasons.WorkingInBC) {
          options = selectOptionWorkPermitSupportDocument;
        } else if (this.statusReason === CanadianStatusReasons.StudyingInBC) {
          options = selectOptionStudyPermitSupportDocument;
        } else if (this.statusReason === CanadianStatusReasons.ReligiousWorker) {
          options = selectOptionReligiousWorkSupportDocument;
        } else if (this.statusReason === CanadianStatusReasons.Diplomat) {
          options = selectOptionDiplomaticFoilSupportDocument;
        } else if (this.statusReason === CanadianStatusReasons.Visiting) {
          options = selectOptionVisitorVisaSupportDocument;
        }
      } else {
        options = selectOptionsCitizenshipSupportDocuments;
      }

      return options;
    },
    canadaArrivalDateIsRequired() {
      if (
        this.statusReason === this.canadianStatusReasons.MovingFromProvince &&
        this.status !== this.statusOptions.TemporaryResident
      ) {
        return false;
      }
      if (this.status === this.statusOptions.Citizen && this.livedInBCSinceBirth === "N") {
        return false;
      }
      if (
        this.status === this.statusOptions.PermanentResident &&
        this.statusReason === this.canadianStatusReasons.LivingInBCWithoutMSP
      ) {
        return false;
      }
      return true;
    },
    canadaArrivalDateLabel() {
      if (this.canadaArrivalDateIsRequired === true) {
        return "Arrival date in Canada";
      } else {
        return "Arrival date in Canada (Optional)";
      }
    },
    bcMoveDateLabel() {
      if (this.statusReason === this.canadianStatusReasons.LivingInBCWithoutMSP) {
        return "Most recent move to B.C.";
      } else {
        return "Arrival date in B.C.";
      }
    },
    showPreviousHealthNumber() {
      return this.statusReason === this.canadianStatusReasons.MovingFromProvince;
    },
    showLivedInBCSinceBirth() {
      return (
        this.status === this.statusOptions.Citizen &&
        this.statusReason === this.canadianStatusReasons.LivingInBCWithoutMSP
      );
    },
    showMoveDateInputs() {
      return (
        this.statusReason !== this.canadianStatusReasons.LivingInBCWithoutMSP ||
        this.status !== this.statusOptions.Citizen ||
        this.livedInBCSinceBirth === "N"
      );
    },
    showOriginTextField() {
      return (
        this.status === this.statusOptions.TemporaryResident ||
        (this.status === this.statusOptions.PermanentResident &&
          this.statusReason === this.canadianStatusReasons.LivingInBCWithoutMSP)
      );
    },
    showMovedPermanentlyQuestion() {
      // Not sure if this always shows but it seems like it so far
      return true;
    },
    showProvinceSelector() {
      if (this.status === this.statusOptions.Citizen) {
        return (
          this.statusReason === this.canadianStatusReasons.MovingFromProvince ||
          (this.statusReason === this.canadianStatusReasons.LivingInBCWithoutMSP &&
            this.livedInBCSinceBirth === "N")
        );
      } else if (this.status === this.statusOptions.PermanentResident) {
        return this.statusReason === this.canadianStatusReasons.MovingFromProvince;
      }

      return false;
    },
    showCountrySelector() {
      if (this.status === this.statusOptions.Citizen) {
        return this.statusReason === this.canadianStatusReasons.MovingFromCountry;
      } else if (this.status === this.statusOptions.PermanentResident) {
        return this.statusReason === this.canadianStatusReasons.MovingFromCountry;
      }

      return false;
    },
    showDischargeInputs() {
      return this.status === this.statusOptions.Citizen;
    },
    isAddressValidatorEnabled() {
      return spaEnvService.values.SPA_ENV_JHA_ENABLE_ADDRESS_VALIDATOR === "true";
    },
    citizenshipSamples() {
      if (this.genderMatches === "N") {
        return [this.citizenshipSupportDocumentType, SupportDocumentTypes.ChangeGenderDocs];
      } else {
        return this.citizenshipSupportDocumentType;
      }
    },
  },
  watch: {
    ageRange() {
      if (this.pageLoaded) {
        this.statusReason = null;
        this.v$.statusReason.$reset();

        this.saveData();
      }
    },
    firstName() {
      this.saveData();
    },
    middleName() {
      this.saveData();
    },
    lastName() {
      this.saveData();
    },
    birthDate() {
      this.saveData();
    },
    personalHealthNumber() {
      this.saveData();
    },
    gender() {
      this.saveData();
    },
    status() {
      if (this.pageLoaded) {
        this.statusReason = null;
        this.v$.statusReason.$reset();

        this.saveData();
      }
    },
    statusReason() {
      if (this.pageLoaded) {
        this.citizenshipSupportDocumentType = null;
        this.genderMatches = null;
        this.citizenshipSupportDocuments = [];
        this.isNameChanged = null;
        this.livedInBCSinceBirth = null;
        this.previousHealthNumber = null;
        this.madePermanentMove = null;
        this.moveFromOrigin = null;
        this.recentBCMoveDate = null;
        this.canadaArrivalDate = null;
        this.recentBCMoveDateData = null;
        this.canadaArrivalDateData = null;
        this.outsideBCLast12Months = null;
        this.hasPreviousBCHealthNumber = null;
        this.hasBeenReleasedFromInstitution = null;

        this.v$.citizenshipSupportDocumentType.$reset();
        this.v$.genderMatches.$reset();
        this.v$.citizenshipSupportDocuments.$reset();
        this.v$.isNameChanged.$reset();
        this.v$.livedInBCSinceBirth.$reset();
        this.v$.madePermanentMove.$reset();
        this.v$.moveFromOrigin.$reset();
        this.v$.recentBCMoveDate.$reset();
        this.v$.canadaArrivalDate.$reset();
        this.v$.outsideBCLast12Months.$reset();
        this.v$.hasPreviousBCHealthNumber.$reset();
        this.v$.hasBeenReleasedFromInstitution.$reset();

        this.saveData();
      }
    },
    citizenshipSupportDocumentType() {
      if (this.pageLoaded) {
        this.citizenshipSupportDocuments = [];
        this.v$.citizenshipSupportDocuments.$reset();

        this.saveData();
      }
    },
    genderMatches() {
      this.saveData();
    },
    citizenshipSupportDocuments() {
      this.saveData();
    },
    isNameChanged() {
      if (this.pageLoaded) {
        this.nameChangeSupportDocumentType = null;
        this.v$.nameChangeSupportDocumentType.$reset();

        this.saveData();
      }
    },
    nameChangeSupportDocumentType() {
      if (this.pageLoaded) {
        this.nameChangeSupportDocuments = [];
        this.v$.nameChangeSupportDocuments.$reset();

        this.saveData();
      }
    },
    nameChangeSupportDocuments() {
      this.saveData();
    },
    moveFromOrigin() {
      this.saveData();
    },
    livedInBCSinceBirth() {
      if (this.pageLoaded) {
        this.moveFromOrigin = null;
        this.canadaArrivalDate = null;
        this.canadaArrivalDateData = null;
        this.recentBCMoveDate = null;
        this.recentBCMoveDateData = null;
        this.v$.moveFromOrigin.$reset();
        this.v$.canadaArrivalDate.$reset();
        this.v$.recentBCMoveDate.$reset();

        this.saveData();
      }
    },
    previousHealthNumber() {
      this.saveData();
    },
    recentBCMoveDate() {
      this.saveData();
    },
    canadaArrivalDate() {
      this.saveData();
    },
    madePermanentMove() {
      this.saveData();
    },
    outsideBCLast12Months() {
      if (this.pageLoaded) {
        this.outsideBCLast12MonthsReason = null;
        this.outsideBCLast12MonthsDestination = null;
        this.outsideBCLast12MonthsDepartureDate = null;
        this.outsideBCLast12MonthsDepartureDateData = null;
        this.outsideBCLast12MonthsReturnDate = null;
        this.outsideBCLast12MonthsReturnDateData = null;
        this.v$.outsideBCLast12MonthsReason.$reset();
        this.v$.outsideBCLast12MonthsDestination.$reset();
        this.v$.outsideBCLast12MonthsDepartureDate.$reset();
        this.v$.outsideBCLast12MonthsReturnDate.$reset();

        this.saveData();
      }
    },
    outsideBCLast12MonthsReason() {
      this.saveData();
    },
    outsideBCLast12MonthsDestination() {
      this.saveData();
    },
    outsideBCLast12MonthsDepartureDate() {
      this.saveData();
    },
    outsideBCLast12MonthsReturnDate() {
      this.saveData();
    },
    hasPreviousBCHealthNumber() {
      if (this.pageLoaded) {
        this.previousBCHealthNumber = null;
        this.v$.previousBCHealthNumber.$reset();

        this.saveData();
      }
    },
    previousBCHealthNumber() {
      this.saveData();
    },
    hasBeenReleasedFromInstitution() {
      if (this.pageLoaded) {
        this.dischargeDate = null;
        this.dischargeDateData = null;
        this.v$.dischargeDate.$reset();

        this.saveData();
      }
    },
    dischargeDate() {
      this.saveData();
    },
    schoolName() {
      this.saveData();
    },
    schoolAddressLine1() {
      this.saveData();
    },
    schoolAddressLine2() {
      this.saveData();
    },
    schoolAddressLine3() {
      this.saveData();
    },
    schoolCity() {
      this.saveData();
    },
    schoolProvinceOrState() {
      this.saveData();
    },
    schoolCountry(newVal, oldVal) {
      // If they switch countries, make them reselect province / state
      if (this.pageLoaded && newVal !== oldVal) {
        this.schoolProvinceOrState = null;
      }

      this.saveData();
    },
    schoolPostalCode() {
      this.saveData();
    },
    schoolDepartureDate() {
      this.saveData();
    },
    schoolCompletionDate() {
      this.saveData();
    },
    willResideInBCAfterStudies() {
      this.saveData();
    },
  },
  created() {
    setTimeout(() => {
      this.pageLoaded = true;
    }, 0);

    this.collapsed = this.childData.collapsed;
    this.ageRange = this.childData.ageRange;
    this.firstName = this.childData.firstName;
    this.middleName = this.childData.middleName;
    this.lastName = this.childData.lastName;
    this.birthDate = this.childData.birthDate;
    this.personalHealthNumber = this.childData.personalHealthNumber;
    this.gender = this.childData.gender;
    this.status = this.childData.status;
    this.statusReason = this.childData.statusReason;
    this.citizenshipSupportDocumentType = this.childData.citizenshipSupportDocumentType;
    this.genderMatches = this.childData.genderMatches;
    this.citizenshipSupportDocuments = this.childData.citizenshipSupportDocuments;
    this.isNameChanged = this.childData.isNameChanged;
    this.nameChangeSupportDocumentType = this.childData.nameChangeSupportDocumentType;
    this.nameChangeSupportDocuments = this.childData.nameChangeSupportDocuments;

    this.moveFromOrigin = this.childData.moveFromOrigin;
    this.livedInBCSinceBirth = this.childData.livedInBCSinceBirth;
    this.previousHealthNumber = this.childData.previousHealthNumber;
    this.recentBCMoveDate = this.childData.recentBCMoveDate;
    this.canadaArrivalDate = this.childData.canadaArrivalDate;
    this.madePermanentMove = this.childData.madePermanentMove;
    this.outsideBCLast12Months = this.childData.outsideBCLast12Months;
    this.outsideBCLast12MonthsReason = this.childData.outsideBCLast12MonthsReason;
    this.outsideBCLast12MonthsDestination = this.childData.outsideBCLast12MonthsDestination;
    this.outsideBCLast12MonthsDepartureDate = this.childData.outsideBCLast12MonthsDepartureDate;
    this.outsideBCLast12MonthsReturnDate = this.childData.outsideBCLast12MonthsReturnDate;
    this.hasPreviousBCHealthNumber = this.childData.hasPreviousBCHealthNumber;
    this.previousBCHealthNumber = this.childData.previousBCHealthNumber;
    this.hasBeenReleasedFromInstitution = this.childData.hasBeenReleasedFromInstitution;
    this.dischargeDate = this.childData.dischargeDate;

    this.schoolName = this.childData.schoolName;
    this.schoolAddressLine1 = this.childData.schoolAddressLine1;
    this.schoolAddressLine2 = this.childData.schoolAddressLine2;
    this.schoolAddressLine3 = this.childData.schoolAddressLine3;
    this.schoolCity = this.childData.schoolCity;
    this.schoolProvinceOrState = this.childData.schoolProvinceOrState;
    this.schoolCountry = this.childData.schoolCountry ? this.childData.schoolCountry : "Canada";
    this.schoolPostalCode = this.childData.schoolPostalCode;
    this.schoolDepartureDate = this.childData.schoolDepartureDate;
    this.schoolCompletionDate = this.childData.schoolCompletionDate;
    this.willResideInBCAfterStudies = this.childData.willResideInBCAfterStudies;
  },
  validations() {
    const validations = {
      ageRange: {},
      firstName: {
        required,
        nameValidator,
      },
      middleName: {
        nameValidator: optionalValidator(nameValidator),
      },
      lastName: {
        required,
        nameValidator,
      },
      birthDate: {
        required: dateDataRequiredValidator(this.birthDateData),
        dateDataValidator: dateDataValidator(this.birthDateData),
        distantPastValidator: optionalValidator(distantPastValidator),
        birthDatePastValidator: optionalValidator(birthDatePastValidator),
        birthDateYouthValidator: optionalValidator(birthDateYouthValidator),
        birthDateStudentValidator: optionalValidator(birthDateStudentValidator),
      },
      personalHealthNumber: {},
      gender: {},
      status: {},
      statusReason: {},
      citizenshipSupportDocumentType: {},
      genderMatches: {},
      citizenshipSupportDocuments: {},
      isNameChanged: {},
      nameChangeSupportDocumentType: {},
      nameChangeSupportDocuments: {},
      livedInBCSinceBirth: {},
      madePermanentMove: {},
      moveFromOrigin: {},
      previousHealthNumber: {},
      recentBCMoveDate: {},
      canadaArrivalDate: {},
      outsideBCLast12Months: {},
      outsideBCLast12MonthsReason: {},
      outsideBCLast12MonthsDestination: {},
      outsideBCLast12MonthsDepartureDate: {},
      outsideBCLast12MonthsReturnDate: {},
      hasPreviousBCHealthNumber: {},
      previousBCHealthNumber: {},
      hasBeenReleasedFromInstitution: {},
      dischargeDate: {},
      schoolName: {},
      schoolAddressLine1: {},
      schoolAddressLine2: {},
      schoolAddressLine3: {},
      schoolCity: {},
      schoolProvinceOrState: {},
      schoolCountry: {},
      schoolPostalCode: {},
      schoolDepartureDate: {},
      schoolCompletionDate: {},
      willResideInBCAfterStudies: {},
    };

    if (this.requestAgeRange) {
      validations.ageRange.required = required;
    }

    if (this.requestPersonalHealthNumber) {
      validations.personalHealthNumber.required = required;
      validations.personalHealthNumber.phnValidator = optionalValidator(phnValidator);
      validations.personalHealthNumber.phnFirstDigitValidator =
        optionalValidator(phnFirstDigitValidator);
      validations.personalHealthNumber.uniquePHNValidator = optionalValidator(uniquePHNValidator);
    }

    if (this.requestGender) {
      validations.gender.required = required;
    }

    if (this.requestImmigrationStatus) {
      validations.status.required = required;
      validations.statusReason.required = required;
      validations.citizenshipSupportDocumentType.required = required;
      validations.genderMatches.required = required;
      validations.citizenshipSupportDocuments.required = required;
      validations.isNameChanged.required = required;
      validations.madePermanentMove.required = required;
      validations.madePermanentMove.permanentMoveValidator =
        optionalValidator(permanentMoveValidator);
      validations.outsideBCLast12Months.required = required;
      validations.hasPreviousBCHealthNumber.required = required;

      if (this.isNameChanged === "Y") {
        validations.nameChangeSupportDocumentType.required = required;
        validations.nameChangeSupportDocuments.required = required;
      }

      if (this.showLivedInBCSinceBirth) {
        validations.livedInBCSinceBirth.required = required;
      }

      if (this.showOriginTextField) {
        validations.moveFromOrigin.required = required;
        validations.moveFromOrigin.cityStateProvinceContentValidator =
          cityStateProvinceContentValidator;
      }

      if (this.showProvinceSelector) {
        validations.moveFromOrigin.required = required;
        validations.moveFromOrigin.nonBCValidator = nonBCValidator;
      }

      if (this.showCountrySelector) {
        validations.moveFromOrigin.required = required;
        validations.moveFromOrigin.nonCanadaValidator = nonCanadaValidator;
      }

      if (this.showMoveDateInputs) {
        validations.recentBCMoveDate.required = dateDataRequiredValidator(
          this.recentBCMoveDateData
        );
        validations.recentBCMoveDate.dateDataValidator = dateDataValidator(
          this.recentBCMoveDateData
        );
        validations.recentBCMoveDate.dateOrderValidator = dateOrderValidator;
        validations.recentBCMoveDate.beforeBirthdateValidator = beforeBirthdateValidator;
        validations.recentBCMoveDate.pastDateValidator = optionalValidator(pastDateValidator);

        validations.canadaArrivalDate.required = canadaArrivalDateRequiredChildValidator(
          this.canadaArrivalDateData,
          this.canadaArrivalDateIsRequired
        );

        validations.canadaArrivalDate.dateDataValidator = dateDataValidator(
          this.canadaArrivalDateData
        );
        validations.canadaArrivalDate.dateOrderValidator = optionalValidator(dateOrderValidator);
        validations.canadaArrivalDate.beforeBirthdateValidator =
          optionalValidator(beforeBirthdateValidator);
        validations.canadaArrivalDate.pastDateValidator = optionalValidator(pastDateValidator);
      }

      if (this.outsideBCLast12Months === "Y") {
        validations.outsideBCLast12MonthsReason.required = required;
        validations.outsideBCLast12MonthsReason.reasonDestinationContentValidator =
          reasonDestinationContentValidator;
        validations.outsideBCLast12MonthsDestination.required = required;
        validations.outsideBCLast12MonthsDestination.reasonDestinationContentValidator =
          reasonDestinationContentValidator;
        validations.outsideBCLast12MonthsDepartureDate.required = dateDataRequiredValidator(
          this.outsideBCLast12MonthsDepartureDateData
        );
        validations.outsideBCLast12MonthsDepartureDate.dateDataValidator = dateDataValidator(
          this.outsideBCLast12MonthsDepartureDateData
        );
        validations.outsideBCLast12MonthsDepartureDate.departureDateValidator =
          optionalValidator(departureDateValidator);

        validations.outsideBCLast12MonthsReturnDate.required = dateDataRequiredValidator(
          this.outsideBCLast12MonthsReturnDateData
        );
        validations.outsideBCLast12MonthsReturnDate.dateDataValidator = dateDataValidator(
          this.outsideBCLast12MonthsReturnDateData
        );
        validations.outsideBCLast12MonthsReturnDate.returnDateValidator =
          optionalValidator(returnDateValidator);
      }

      if (this.hasPreviousBCHealthNumber === "Y") {
        validations.previousBCHealthNumber.phnValidator = optionalValidator(phnValidator);
        validations.previousBCHealthNumber.phnFirstDigitValidator =
          optionalValidator(phnFirstDigitValidator);
      }

      if (this.showDischargeInputs) {
        validations.hasBeenReleasedFromInstitution.required = required;

        if (this.hasBeenReleasedFromInstitution === "Y") {
          validations.dischargeDate.required = dateDataRequiredValidator(this.dischargeDateData);
          validations.dischargeDate.dateDataValidator = dateDataValidator(this.dischargeDateData);
          validations.dischargeDate.dischargeDateValidator =
            optionalValidator(dischargeDateValidator);
          validations.dischargeDate.pastDateValidator = optionalValidator(pastDateValidator);
        }
      }
    }

    if (this.requestSchoolInfo) {
      validations.schoolName.required = required;
      validations.schoolName.schoolNameContentValidator = schoolNameContentValidator;
      validations.schoolAddressLine1.required = required;
      validations.schoolAddressLine1.addressLineContentValidator = addressLineContentValidator;
      validations.schoolAddressLine2.addressLineContentValidator = addressLineContentValidator;
      validations.schoolAddressLine3.addressLineContentValidator = addressLineContentValidator;
      validations.schoolCity.required = required;
      validations.schoolCity.cityStateProvinceContentValidator = cityStateProvinceContentValidator;
      validations.schoolProvinceOrState.required = required;
      validations.schoolProvinceOrState.cityStateProvinceContentValidator =
        cityStateProvinceContentValidator;
      validations.schoolCountry.required = required;
      validations.schoolPostalCode.required = required;

      if (this.schoolCountry === "Canada") {
        validations.schoolPostalCode.completePostalCodeValidator = completePostalCodeValidator;
      } else {
        validations.schoolPostalCode.specialCharacterValidator =
          optionalValidator(specialCharacterValidator);
      }

      validations.schoolDepartureDate.dateDataValidator = dateDataValidator(
        this.schoolDepartureDateData
      );
      validations.schoolDepartureDate.pastDateValidator = optionalValidator(pastDateValidator);

      if (this.schoolProvinceOrState !== "British Columbia") {
        validations.schoolDepartureDate.required = dateDataRequiredValidator(
          this.schoolDepartureDateData
        );
      }

      validations.schoolCompletionDate.required = dateDataRequiredValidator(
        this.schoolCompletionDateData
      );
      validations.schoolCompletionDate.dateDataValidator = dateDataValidator(
        this.schoolCompletionDateData
      );
      validations.schoolCompletionDate.futureDateValidator = optionalValidator(futureDateValidator);

      validations.willResideInBCAfterStudies.required = required;
      validations.willResideInBCAfterStudies.permanentMoveValidator =
        optionalValidator(permanentMoveValidator);
    }

    return validations;
  },
  methods: {
    saveData() {
      if (this.pageLoaded) {
        const childData = {
          collapsed: this.collapsed,
          ageRange: this.ageRange,
          firstName: this.firstName,
          middleName: this.middleName,
          lastName: this.lastName,
          birthDate: this.birthDate,
          personalHealthNumber: this.personalHealthNumber,
          gender: this.gender,

          status: this.status,
          statusReason: this.statusReason,
          citizenshipSupportDocumentType: this.citizenshipSupportDocumentType,
          genderMatches: this.genderMatches,
          citizenshipSupportDocuments: this.citizenshipSupportDocuments,
          isNameChanged: this.isNameChanged,
          nameChangeSupportDocumentType: this.nameChangeSupportDocumentType,
          nameChangeSupportDocuments: this.nameChangeSupportDocuments,

          moveFromOrigin: this.moveFromOrigin,
          livedInBCSinceBirth: this.livedInBCSinceBirth,
          previousHealthNumber: this.previousHealthNumber,
          recentBCMoveDate: this.recentBCMoveDate,
          canadaArrivalDate: this.canadaArrivalDate,
          madePermanentMove: this.madePermanentMove,
          outsideBCLast12Months: this.outsideBCLast12Months,
          outsideBCLast12MonthsReason: this.outsideBCLast12MonthsReason,
          outsideBCLast12MonthsDestination: this.outsideBCLast12MonthsDestination,
          outsideBCLast12MonthsDepartureDate: this.outsideBCLast12MonthsDepartureDate,
          outsideBCLast12MonthsReturnDate: this.outsideBCLast12MonthsReturnDate,
          hasPreviousBCHealthNumber: this.hasPreviousBCHealthNumber,
          previousBCHealthNumber: this.previousBCHealthNumber,
          hasBeenReleasedFromInstitution: this.hasBeenReleasedFromInstitution,
          dischargeDate: this.dischargeDate,

          schoolName: this.schoolName,
          schoolAddressLine1: this.schoolAddressLine1,
          schoolAddressLine2: this.schoolAddressLine2,
          schoolAddressLine3: this.schoolAddressLine3,
          schoolCity: this.schoolCity,
          schoolProvinceOrState: this.schoolProvinceOrState,
          schoolCountry: this.schoolCountry,
          schoolPostalCode: this.schoolPostalCode,
          schoolDepartureDate: this.schoolDepartureDate,
          schoolCompletionDate: this.schoolCompletionDate,
          willResideInBCAfterStudies: this.willResideInBCAfterStudies,
        };

        this.$emit("updateChild", childData);
      }
    },
    handleBlurField(validationObject) {
      if (validationObject) {
        validationObject.$touch();
      }
    },
    handleProcessBirthdate(data) {
      this.birthDateData = data;
    },
    handleProcessDateBCMove(data) {
      this.recentBCMoveDateData = data;
    },
    handleProcessDateCanadaArrival(data) {
      this.canadaArrivalDateData = data;
    },
    handleProcessDate12MonthsDeparture(data) {
      this.outsideBCLast12MonthsDepartureDateData = data;
    },
    handleProcessDate12MonthsReturn(data) {
      this.outsideBCLast12MonthsReturnDateData = data;
    },
    handleProcessDateDischarge(data) {
      this.dischargeDateData = data;
    },
    handleProcessDateSchoolDeparture(data) {
      this.schoolDepartureDateData = data;
    },
    handleProcessDateSchoolCompletion(data) {
      this.schoolCompletionDateData = data;
    },
    handleSchoolAddressSelected(address) {
      // prevent "Cannot read property of undefined" error should the address not be complete
      if (address.addressLines) {
        for (let i = 0; i < address.addressLines.length; i++) {
          // replace special characters PRIOR to truncating address lines
          address.addressLines[i] = replaceSpecialCharacters(address.addressLines[i]);
        }
      }

      const addressLines = truncateAddressLines(address.addressLines, 25);

      // Remove all address lines.
      for (let i = 0; i < 3; i++) {
        this[`schoolAddressLine${i + 1}`] = null;
      }
      // Add new address lines.
      for (let i = 0; i < (addressLines.length <= 3 ? addressLines.length : 3); i++) {
        this[`schoolAddressLine${i + 1}`] = addressLines[i];
      }
      this.schoolCountry = replaceSpecialCharacters(address.country);
      this.schoolProvinceOrState = getProvinceNameByCode(address.province);
      this.schoolCity =
        typeof address.city === "string"
          ? replaceSpecialCharacters(address.city).substring(0, 25)
          : null;
      this.schoolPostalCode = replaceSpecialCharacters(address.postalCode);
    },
  },
};
</script>
